# Research: sources/bpf-next/arch/arm/lib/io-readsw-armv3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-readsw-armv3.S`
ARMv3-specific `__raw_readsw`, reading 16-bit stream data when no `ldrh` exists. It panics on odd buffer alignment, manually masks/combines halfwords from 32-bit reads, and provides 8/4/2/1 transfer tails; risk is intentionally fatal handling of bad alignment.
