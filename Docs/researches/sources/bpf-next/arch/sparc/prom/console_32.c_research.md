# Research: sources/bpf-next/arch/sparc/prom/console_32.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/console_32.c`
Purpose: PROM console output for sparc32. Important symbols: `prom_nbputchar()` and `prom_console_write_buf()`. Dependencies/integration: uses `prom_lock`, ROM-vector console operations, and `restore_current()` after firmware calls. Risks/study notes: write loop spins forever on unsupported/error cases because negative returns just retry; only output is implemented here.
