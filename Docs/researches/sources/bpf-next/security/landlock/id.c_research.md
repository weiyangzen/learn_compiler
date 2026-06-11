# Research: sources/bpf-next/security/landlock/id.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/id.c`
Purpose: generates mostly monotonic 64-bit Landlock IDs with boot-time/randomized spacing and KUnit coverage. Important symbols: `next_id`, `init_id()`, `landlock_init_id()`, `get_id_range()`, and `landlock_get_id_range()`. Dependencies: atomic/random helpers and `id.h`. Integration role: currently feeds domain hierarchy IDs for audit logs. Risks/study notes: IDs are not cryptographically hidden; they intentionally trade perfect sequence opacity for sortability and low collision across boots. Initialization bugs are caught only via warning if callers use the counter before `landlock_init_id()`.
