# Research: sources/bpf-next/include/linux/platform_data/crypto-ux500.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/crypto-ux500.h`
- Platform-data definitions for UX500 crypto/hash drivers.
- Important symbols: `struct hash_platform_data` with DMA engine hookup via `mem_to_engine` and `dma_filter`, and `struct cryp_platform_data` with STE DMA40 channel configs for both directions.
- Dependencies: DMAEngine core plus `dma-ste-dma40.h`.
- Integration role: board/platform code supplies DMA routing details to crypto drivers that cannot discover them generically.
- Risks/study notes: the `void *mem_to_engine` field is loosely typed, so consumers must agree on its exact meaning. DMA filter correctness is platform-specific and can silently break channel allocation.
