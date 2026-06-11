# Research: sources/bpf-next/fs/coda/sysctl.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/sysctl.c`
Purpose: registers runtime knobs under `/proc/sys/coda`. Important symbols/config: `coda_table[]` exposes `timeout`, `hard`, and `fake_statfs`, with `proc_dointvec` handlers and modes `0644/0600`. It depends on globals declared in other Coda internals (`coda_timeout`, `coda_hard`, `coda_fake_statfs`). Integration role: operational tuning for upcall timeout/signal behavior and statfs behavior; study note is that registration is idempotent via `fs_table_header`.
