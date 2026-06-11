# Research: sources/bpf-next/arch/arm/lib/io-writesw-armv4.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-writesw-armv4.S`
ARMv4+ `__raw_writesw` using `strh`, with aligned bulk writes and an unaligned-source path that reconstructs halfwords across word boundaries. Endian-specific shift macros (`pull_hbyte0`, `push_hbyte1`) drive the reconstruction.
