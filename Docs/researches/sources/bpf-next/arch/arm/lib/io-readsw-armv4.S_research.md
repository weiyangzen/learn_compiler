# Research: sources/bpf-next/arch/arm/lib/io-readsw-armv4.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-readsw-armv4.S`
ARMv4+ `__raw_readsw` using `ldrh`, with packed aligned transfers and a separate unaligned-buffer path that stitches halfwords across output words. Endianness-specific byte moves are explicit; this is the preferred halfword block-input helper on newer ARM.
