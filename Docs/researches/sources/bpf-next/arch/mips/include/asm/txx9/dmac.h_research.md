# Research: sources/bpf-next/arch/mips/include/asm/txx9/dmac.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/txx9/dmac.h`
- Public DMAC platform-data definitions for Toshiba TXx9 SoCs.
- Key symbols: `txx9dmac_platform_data`, per-channel `txx9dmac_chan_platform_data`, slave descriptor `txx9dmac_slave`, channel limit `TXX9_DMA_MAX_NR_CHANNELS`, and `txx9_dmac_init(...)`.
- Study note: this is Linux DMAEngine integration glue; 64-bit register support is a notable configuration knob.
