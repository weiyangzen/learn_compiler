# Research: sources/bpf-next/drivers/clk/clk-tps68470.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-tps68470.c`
- Purpose: clock provider for the TPS68470 PMIC PLL outputs, exposing one programmable PMIC clock to camera/consumer drivers.
- Important symbols/config:
  - `clk_freqs[]` is a fixed table of supported rates (`19.2`, `20`, `24 MHz`) and the exact divider settings needed for PLL, buck, and boost domains.
  - `struct tps68470_clkdata` stores only `regmap`, cached `rate`, and one `clk_hw`.
  - `tps68470_clk_prepare()` enables PLL output A/B and then sets `PLL_EN`; `set_rate()` writes the full divider set and drive strength.
- Dependencies: parent MFD/regmap from `tps68470`, platform data for consumer aliases, CCF, clkdev registration.
- Integration role:
  - Registers a named clock (`tps68470-clk`) plus optional clkdev aliases for board-specific consumers.
  - Operates as a fixed-choice synthesizer rather than an arbitrary-rate generator.
- Risks:
  - Only three exact output rates are supported; `determine_rate()` rounds to the nearest table entry but `set_rate()` rejects anything not exact.
  - The consumer-registration loop ignores per-consumer failures until the end; an early error can be overwritten by later success.
  - Parent rate is unused throughout; this assumes the PMIC crystal source is fixed and correctly configured.
- Study notes: compact example of a PMIC clock driver where “rate programming” is really selecting among validated vendor presets.
