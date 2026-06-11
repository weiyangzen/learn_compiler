# Research: sources/bpf-next/drivers/clk/clk-si5351.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-si5351.c`
- Purpose: CCF/regmap driver for Si5351A/B/C programmable clock generators with XTAL/CLKIN/VXCO inputs, two PLLs, eight multisynth dividers, and up to eight outputs.
- Important symbols/config:
  - `struct si5351_driver_data` owns input clocks, PLL hw objects, multisynths, and clkouts.
  - `struct si5351_parameters` stores decoded P1/P2/P3 register triplets; `si5351_read_parameters()` / `si5351_write_parameters()` implement the AN619 register format.
  - Distinct clock ops exist for xtal/clkin gates, PLLs, multisynths, and clkouts.
  - DT parser fills `struct si5351_platform_data` from `silabs,pll-source`, `silabs,pll-reset-mode`, and per-output properties like `silabs,multisynth-source`, `silabs,clock-source`, `silabs,drive-strength`, `silabs,disable-state`, `clock-frequency`, `silabs,pll-master`, `silabs,pll-reset`.
- Dependencies: `i2c`, `regmap`, OF, Linux clk framework, `linux/rational.h` for fractional approximation, and `platform_data/si5351.h`.
- Integration role:
  - Maps the chip as a layered clock tree: inputs -> PLLA/PLLB or VXCO -> multisynths -> output dividers.
  - Registers an OF clock provider returning clkouts by single-cell index.
  - Applies policy from DT/platform data before clock registration, including parent muxing and output electrical behavior.
- Risks:
  - Variant B VXCO support is effectively stubbed: prepare warns “unsupported”, recalc returns `0`, and set_rate is a no-op.
  - Many low-level `si5351_set_bits()` / write calls ignore return values, so probe/setup can partially fail without surfacing the error.
  - Fractional approximation uses a fixed `1,000,000` denominator before `rational_best_approximation()`, which is practical but not maximal precision.
- Study notes: the file is structurally clean for comparing Linux CCF abstractions across layers; PLL and multisynth equations are documented inline and mirror the datasheet closely.
