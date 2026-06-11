# Research: sources/bpf-next/arch/arm/lib/io-writesw-armv3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-writesw-armv3.S`
ARMv3-specific `__raw_writesw` for halfword stream output without `strh`. It panics on odd source alignment and expands each 32-bit source word into two duplicated 16-bit writes packed through fullword stores; again, bad alignment is treated as fatal.
