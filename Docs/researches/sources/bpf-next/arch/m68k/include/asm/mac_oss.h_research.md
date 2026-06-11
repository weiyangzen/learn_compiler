# Research: sources/bpf-next/arch/m68k/include/asm/mac_oss.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mac_oss.h`
Purpose: definitions for the IIfx OSS chip, which substitutes for VIA2. Important symbols are `OSS_BASE`, interrupt source indices `OSS_*`, pending-bit masks `OSS_IP_*`, `OSS_POWEROFF`, `struct mac_oss`, and the `oss_*` IRQ API. Integration role is low-level interrupt and power-control support for one Macintosh family. Risk/study note: comments imply A/UX-derived mapping; understanding actual behavior may require cross-checking machine-specific interrupt code.
