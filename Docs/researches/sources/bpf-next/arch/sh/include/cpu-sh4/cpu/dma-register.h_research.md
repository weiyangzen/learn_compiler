# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/dma-register.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/dma-register.h`
- Purpose/key symbols: SH-4/SH-4A DMAC transfer-size metadata. Defines `DMAOR_INIT`, TS mask/shift splits per subtype set, transfer-size enums, `TS_SHIFT`, and `TS_INDEX2VAL()`.
- Dependencies/integration/risks: Central constant layer for DMA engines supporting multiple transfer widths including block modes on SH4A. Risk is subtype-dependent CHCR bit packing.
