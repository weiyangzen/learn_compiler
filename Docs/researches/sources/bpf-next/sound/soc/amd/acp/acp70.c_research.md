# Research: sources/bpf-next/sound/soc/amd/acp/acp70.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp70.c`
- Purpose: ACP7.0/7.1/7.2 platform driver and DAI table.
- Important symbols: `acp70_dai[]` exposes 192 kHz / 32-channel I2S capabilities; probe accepts `ACP70_PCI_ID`, `ACP71_PCI_ID`, or `ACP72_PCI_ID`; it always writes `CLK7_CLK0_DFS_CNTL_N1` to derive 196.608 MHz MCLK before enabling interrupts and registering the shared platform component.
- Dependencies/integration: sits on the same shared ACP PCM/DMA stack and ACP70 resource selection from the PCI layer.
- Risks: unlike Rembrandt/ACP63, MCLK programming is unconditional rather than gated by `soc_mclk`; probe again ignores the return code from `acp_platform_register(dev)`.
- Study notes: ACP70 pairs with the alternative DMA page-table layout in `config_acp_dma()` and with the richer SoundWire ACPI tables in `amd-acp70-acpi-match.c`.
