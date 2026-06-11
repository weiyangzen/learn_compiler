# Research: sources/bpf-next/drivers/clk/meson/axg-audio.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/meson/axg-audio.c`
- Purpose: large macro-driven clock graph for AXG/G12A/SM1 audio clock controllers, covering bus gates, master clocks, sample clocks, TDM routes, pad outputs, PDM/SPDIF, and SM1-specific additions.
- Important symbols: helper macros `AUD_GATE`, `AUD_MUX`, `AUD_DIV`, `AUD_SCLK_DIV`, `AUD_TRIPHASE`, `AUD_PHASE`; variant-specific clock arrays `axg_audio_hw_clks`, `g12a_audio_hw_clks`, `sm1_audio_hw_clks`; probe `axg_audio_clkc_probe()`.
- Dependencies: Meson clock helpers (`clk-regmap`, `clk-phase`, `sclk-div`, `meson-clkc-utils`), auxiliary bus for reset sidecars, regmap MMIO, reset framework, and DT clock IDs from `axg-audio-clkc.h`.
- Integration role: one driver supports three compatible strings with variant-specific clock inventories and max-register limits; probe registers every non-input clock, installs the OF provider, and optionally creates an auxiliary reset device.
- Risks: macro density hides register semantics and makes review difficult; array sparsity and variant sharing require careful ID alignment. The probe skips “input clocks” by assuming indices before `AUD_CLKID_DDR_ARB` are pre-populated, so binding/header consistency is critical.
- Study notes: the file is best read by topology class rather than top-to-bottom. First understand the macros, then the master-clock chains, then the final variant-specific `hw_clks` arrays.
