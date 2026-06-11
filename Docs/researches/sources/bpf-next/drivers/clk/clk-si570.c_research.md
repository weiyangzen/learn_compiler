# Research: sources/bpf-next/drivers/clk/clk-si570.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-si570.c`
- Purpose: driver for Si570/Si571/Si598/Si599 programmable XO/VCXO parts, exposing one adjustable clock with “small change” and “large change” update paths.
- Important symbols/config:
  - `struct clk_si570` caches factory crystal frequency (`fxtal`), current dividers (`n1`, `hs_div`, `rfreq`), current output frequency, and optional divider register offset for 7 ppm parts.
  - `si570_get_defaults()` reads factory configuration from the chip, optionally skipping NVM recall via `silabs,skip-recall`.
  - DT properties used in probe: `temperature-stability`, `factory-fout`, optional `clock-frequency`.
- Dependencies: `i2c`, `regmap`, OF, Linux clk provider APIs, 64-bit arithmetic helpers.
- Integration role:
  - Registers a single clock provider.
  - Uses `si570_set_frequency_small()` for <3500 ppm moves by freezing M and only updating `RFREQ`; larger changes recompute `HS_DIV`/`N1`/`RFREQ` and use DCO freeze/newfreq sequencing.
- Risks:
  - Several `regmap_write()` calls in the update sequences ignore return values, so mid-sequence I/O errors can be missed.
  - Device initialization depends on DT-supplied `factory-fout`; a wrong value corrupts all later frequency calculations because `fxtal` is derived from it.
  - `determine_rate()` validates and computes feasibility but mostly leaves `req->rate` unchanged unless it fails, so rounding behavior is implicit rather than explicit.
- Study notes: the code clearly separates factory-calibration recovery from runtime tuning and is a good reference for Si570-specific freeze/newfreq sequences.
