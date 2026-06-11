# Research: sources/bpf-next/drivers/clk/clk-si5351.h

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-si5351.h`
- Purpose: shared register map, limits, bitfields, and variant enum for the Si5351 driver.
- Important symbols/config:
  - Frequency and divider constraints: `SI5351_PLL_VCO_MIN/MAX`, multisynth/output min/max rates, integer/fractional divider bounds.
  - Register offsets and bit definitions for PLL input selection, output control, disable-state fields, parameter blocks, PLL reset, crystal load, and fanout enable.
  - `enum si5351_variant` distinguishes A, A3 (3-output MSOP), B, and C feature sets.
- Dependencies: included only by `clk-si5351.c`; no code or runtime state.
- Integration role: centralizes hardware ABI constants so the `.c` file can decode and program register layouts without duplicating magic numbers.
- Risks: the header hard-codes silicon limits and register encodings; if reused for a close-but-different derivative, misuse would be silent because there is no validation layer here.
- Study notes: useful reference when tracing P1/P2/P3 packing, output mux bit meanings, or which clocks exist on which variant.
