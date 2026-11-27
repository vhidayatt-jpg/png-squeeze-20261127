# png-squeeze-20261127

Lossless PNG recompressor for make.fun's "Squeeze screenshots into the
smallest PNG, 27 November 2026" bounty.

## What it does

`main.ts` reads 8 screenshots (`/input/i001..i008/image.png`, 1280x720
RGBA, stored PNG) and writes each one back losslessly as a much smaller PNG
to `/output/<id>/image.png`. Every pixel — including the colour of fully
transparent pixels — decodes exactly as in the input.

## How it works

- **Decode** the stored input PNG to RGBA (own CRC32 + zlib inflate).
- **Analyse** each image: opaque or not, grey or colour, how many distinct
  colours, whether a single transparent colour can stand in for alpha.
- **Pick the smallest form** per image, screened cheaply (min-sum filters +
  zlib level 6):
  - palette (colour type 3 + `tRNS`) when there are at most 256 distinct
    colours, trying three palette orders (by count, by luminance, and a
    greedy nearest-neighbour walk);
  - grey (type 0, or type 4 with a transparent grey key) when R = G = B;
  - RGB (type 2) or RGBA (type 6) otherwise, dropping alpha when every
    pixel is opaque, or replacing it with a `tRNS` key when only one
    transparent colour exists.
- **Pick the best filter strategy** per image, screened by real compressed
  size (level 6 for all seven strategies, the top two re-screened with
  zlib level 9): fixed filters 0/1/2/4, a per-row minimum-sum-of-absolute-
  differences choice, a per-row "pairs" choice, and a per-row brute-force
  choice scored with a small-dictionary zlib proxy.
- **Deflate** the winner with zlib level 9 (default and filtered strategies,
  keep the smaller) and write a minimal PNG (only `IHDR`, `PLTE`, `tRNS`,
  `IDAT`, `IEND`).
- Everything is **deterministic**: fixed amounts of work only — no clock,
  no randomness, no environment, no network. Two runs produce byte-identical
  output. One run handles all 8 instances in ~11-27 s on this machine,
  well inside the 60 s limit.

## Scores (official scorer)

| set | score |
|---|---|
| practice | 703,022 |
| testA (generated) | 715,033 |
| testB (generated) | 717,890 |
| testC (generated) | 703,332 |

House baseline (fixed-paeth) on the practice set: 420,399. Scale (the
reference "scale" compressor) scores 666,667 by construction. All 8
instances answered, pixels exact, runs byte-identical, on every set above.

## Run

```sh
node main.ts
```

Reads `/input/<id>/image.png`, writes `/output/<id>/image.png`.
Node 22+, standard library only, no dependencies, no network.

## License

MIT — see `LICENSE`.
