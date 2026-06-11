# Research: sources/bpf-next/drivers/clk/clk-si544.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-si544.c`
- Purpose: driver for Si544 programmable oscillators, exposing a single adjustable output clock with coarse divider programming plus fine ppm adjustment.
- Important symbols/config:
  - `struct clk_si544_muldiv` represents feedback divider, HS/LS dividers, and `delta_m` fine trim.
  - `si544_calc_muldiv()` computes a full retune; `si544_set_delta_m()` handles small changes via ADPLL trim.
  - Device speed grade is passed from match data into `max_freq`; constants define `FXO`, `FVCO_MIN`, divider limits, and fine-adjust range.
- Dependencies: `i2c`, `regmap`, Linux clk provider APIs, 64-bit math helpers.
- Integration role:
  - Registers a single OF clock provider (`of_clk_hw_simple_get`).
  - `set_rate()` chooses between a cheap trim-only update for <=950 ppm changes and a full disable/reprogram/calibrate cycle otherwise.
- Risks:
  - Full retune uses fixed sleeps (`10-12 ms`) after calibration rather than polling hardware status.
  - On reprogramming failure after output disable, comments note the state may be undefined and the output is left disabled.
  - No parent clock modeling exists; the internal XO assumptions are baked into formulas.
- Study notes: this is a compact example of a clock driver with two control planes: exact synthesizer programming and fine frequency steering.
