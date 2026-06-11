# Research: sources/bpf-next/drivers/clk/clk-si5341.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-si5341.c`
- Purpose: I2C/common-clock-framework driver for Silicon Labs Si5340/41/42/44/45 jitter attenuators/clock generators, modeling one PLL/VCO, multiple synthesizers, and per-output dividers/muxes.
- Important symbols/config:
  - `struct clk_si5341` is the device root; `clk_si5341_synth` and `clk_si5341_output` wrap CCF clocks.
  - Register topology is encoded by `si5341_reg_output_offset[]` / `si5341_reg_rdiv_offset[]`, switched by detected chip ID in `si5341_probe_chip_id()`.
  - `si5341_reg_defaults[]`, `si5341_send_preamble()`, and `si5341_finalize_defaults()` implement the vendor programming sequence when re-initialization is required.
  - DT properties drive runtime behavior: `silabs,reprogram`, `silabs,xaxb-ext-clk`, `silabs,iovdd-33`, `silabs,pll-m-num`, `silabs,pll-m-den`, per-output `silabs,format`, `silabs,common-mode`, `silabs,amplitude`, `silabs,synth-master`, `always-on`.
- Dependencies: `i2c`, `regmap` with paged register windows, Linux clk provider APIs, optional per-output regulators (`vddoN`), OF clock provider, sysfs attributes for lock/input status.
- Integration role:
  - Exposes a 3-level clock tree: PLL root, synths, outputs; OF lookup uses `(group, index)` where group `0=output`, `1=synth`, `2=PLL`.
  - Handles parent selection between up to 3 input pins plus XTAL/extclk, then programs synth fractional dividers and output `R` dividers.
  - Publishes status via sysfs: `input_present`, `pll_locked`, sticky variants, and `clear_sticky`.
- Risks:
  - `si5341_synth_program()` overwrites the result from `si5341_encode_44_32()` before checking it, so a bulk-write failure can be silently lost.
  - Several regmap writes in probe/output setup ignore return values, especially output format/common-mode/VDD mux programming.
  - `freq_vco` is cached in `si5341_clk_recalc_rate()` and then reused by synth logic; correctness depends on that root rate path being evaluated first or refreshed after reconfiguration.
- Study notes: this file is a good example of a Linux clk driver that combines vendor “magic” init scripts, paged regmap access, OF-described clock topology, and dynamic clock tree registration.
