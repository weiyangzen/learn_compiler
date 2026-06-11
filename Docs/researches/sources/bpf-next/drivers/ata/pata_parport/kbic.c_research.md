# Research: sources/bpf-next/drivers/ata/pata_parport/kbic.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/kbic.c`
Dual-protocol backend for KingByte KBIC-951A and KBIC-971A chips, sharing most transfer logic but differing in wakeup/connect sequences. Important symbols are `kbic_read_regr()`/`kbic_write_regr()`, separate `k951_*` and `k971_*` connect/log wrappers, and explicit double registration in `kbic_init()`. It depends on raw parallel-port I/O, especially `r12w()` word reads from `port + 1`, and integrates through the shared parport ATA core. Risks/study notes: binding the wrong wakeup sequence to the wrong chip is explicitly called out as harmful; word/dword write paths perform swapped ordering and assume count alignment.
