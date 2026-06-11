# Research: sources/bpf-next/include/dt-bindings/clock/nuvoton,npcm845-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/nuvoton,npcm845-clk.h`
Purpose: NPCM8XX/NPCM845 successor header expanding the NPCM7xx model with extra UART, SPI, reset/RCP-related, pre-divider, ATB, and thermal clocks. Important symbols are `NPCM8XX_CLK_*` up to `NPCM8XX_CLK_MCBYPCK`, with `NPCM8XX_NUM_CLOCKS` as the size boundary.
Dependencies/integration: same flat indexed-provider model as NPCM7xx, but with a larger ABI surface. Risks/study notes: the numbering is not compatible with the NPCM7xx file despite similar names; consumers must use the correct SoC-specific header.
