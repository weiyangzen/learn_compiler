# Research: sources/bpf-next/arch/sparc/prom/console_64.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/console_64.c`
Purpose: PROM console output for sparc64 via IEEE-1275 `"write"` service. Important symbols: `__prom_console_write_buf()` and `prom_console_write_buf()`. Dependencies/integration: builds `args[]` and calls `p1275_cmd_direct`; uses `prom_stdout`. Risks/study notes: buffer-advance logic appears suspicious: after a partial write it does `buf += len` instead of `buf += n`, which would skip incorrectly if `n < len`.
