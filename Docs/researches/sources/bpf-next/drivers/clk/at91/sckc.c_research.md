# Research: sources/bpf-next/drivers/clk/at91/sckc.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/at91/sckc.c`
Purpose: slow-clock controller support for multiple AT91/Microchip families, covering RC oscillator, crystal oscillator, and slow-clock parent switching. Important symbols: `clk_slow_bits` abstracts register bit positions; clock implementations are `clk_slow_osc`, `clk_sama5d4_slow_osc`, `clk_slow_rc_osc`, and `clk_sam9x5_slow`; key setup entrypoints are `at91sam9x5_sckc_register()`, `of_sam9x60_sckc_setup()`, and `of_sama5d4_sckc_setup()`. Dependencies: OF iomap/provider APIs, common clock framework, DT parent lookup, and family-specific `CLK_OF_DECLARE` compatibles. Integration/risk/study notes: switching waits use `SLOWCK_SW_TIME_USEC`; several paths preserve DT backward compatibility by probing child nodes; SAMA5D4’s slow oscillator is modeled as “prepared after delay” rather than directly toggling enable bits, so behavior depends on boot firmware and current selection state.
