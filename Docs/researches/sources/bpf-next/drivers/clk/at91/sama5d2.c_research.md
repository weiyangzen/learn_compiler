# Research: sources/bpf-next/drivers/clk/at91/sama5d2.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/sama5d2.c`
Purpose: Monolithic PMC setup for SAMA5D2 combining classic PLLA/plladiv, audio PLL frac/pad/pmc clocks, UTMI, H32MX, dual peripheral domains, generated clocks, and optional I2S muxes. Important symbols are `mck_characteristics`, `plla_characteristics`, `sama5d2_pcr_layout`, the split `sama5d2_periph32ck[]` vs `sama5d2_periphck[]` inventories, `sama5d2_gck[]` with audio-related `chg_pid = 5`, and `sama5d2_pmc_setup()`. Dependencies span most helper drivers in this directory plus a possible `"atmel,sama5d2-sfr"` syscon for UTMI trim and I2S mux registration. Integration role is to export a rich PMC provider where some peripherals are parented from `masterck_div`, others from `h32mxck`, and audio-capable generated clocks can retune the audio PLL PMC output. Risks/study notes: the split clock-parent domains and audio-specific generated clock behavior make this setup easy to misread, and like other monolithic constructors it does only shallow cleanup after partial registration failure.
