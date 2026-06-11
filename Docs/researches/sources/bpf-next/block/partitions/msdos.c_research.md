# Research: sources/bpf-next/block/partitions/msdos.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/msdos.c`
Primary MBR/EBR parser for DOS-style disks: it validates the `0x55aa` signature, distinguishes FAT boot sectors from partitioned disks, skips GPT protective MBRs, creates primary and extended partitions, and optionally descends into BSD, Solaris, UnixWare, Minix, and AIX-related subformats. Important symbols are `parse_extended()`, `set_info()`, the subtype table, and helpers for unaligned LE reads; risks are loop/size heuristics in extended-chain walking, many legacy-format exceptions, sector-size scaling on non-512 logical sectors, and permissive fallback behavior around boot indicators and embedded sublabels; study this as the central partition parser.
