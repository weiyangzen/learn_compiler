# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100-audio.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100-audio.c`
- Purpose: JH7100 audio-domain clock controller driver using the generic JH71x0 register format.
- Important symbols/configuration: `jh7100_audclk_data[]` defines all clocks with `JH71X0_*` macros; probe allocates `jh71x0_clk_priv`, resolves internal vs external parents, then registers each `clk_hw`.
- Dependencies/integration: depends on `dt-bindings/clock/starfive-jh7100-audio.h` IDs and `clk-starfive-jh71x0.h` generic ops; provider is registered with `devm_of_clk_add_hw_provider()`.
- Risks/study notes: parent resolution for some external IDs is explicit but incomplete by design; any dt-binding mismatch breaks the table-driven registration silently at probe time.
