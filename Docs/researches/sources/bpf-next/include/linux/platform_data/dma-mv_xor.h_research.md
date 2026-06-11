# Research: sources/bpf-next/include/linux/platform_data/dma-mv_xor.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dma-mv_xor.h`
- Marvell XOR DMA platform-data definition.
- Important symbols: device name `MV_XOR_NAME`, `struct mv_xor_channel_data` with `dma_cap_mask_t`, and `struct mv_xor_platform_data` with a channel array.
- Dependencies: DMAEngine and `linux/mbus.h`.
- Integration role: board/platform code describes per-channel capability masks for the XOR engine.
- Risks/study notes: this interface is very sparse; channel count is implicit in external registration, so consumers must know how many entries the `channels` pointer references.
