# Research: sources/bpf-next/include/linux/sh_dma.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/sh_dma.h`
- Purpose: platform data definitions for the SuperH DMAEngine driver.
- Important symbols: `struct sh_dmae_slave`, `sh_dmae_slave_config`, `sh_dmae_channel`, `sh_dmae_pdata`; hardware bit constants for `DMAOR`, source/destination address modes, request select, and `CHCR`.
- Dependencies/configuration: depends on dmaengine core and the shared `shdma-base.h`; platform code describes slave mappings, channel register offsets, transfer-size bit encodings, and controller quirks via `sh_dmae_pdata`.
- Integration role: board/SoC code feeds these descriptions into the SH DMAE driver so generic code can configure per-channel CHCR/DMARS state.
- Risks: the pdata contains many hardware-layout booleans (`no_dmars`, `chclr_present`, `slave_only`); mismatches will break channel setup or reset behavior in subtle ways.
- Study notes: this file is mostly static hardware metadata; actual descriptor handling lives in the shared SHDMA base and concrete driver code.
