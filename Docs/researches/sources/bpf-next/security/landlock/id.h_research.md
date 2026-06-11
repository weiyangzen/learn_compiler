# Research: sources/bpf-next/security/landlock/id.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/id.h`
Purpose: small audit-gated declaration header for ID initialization/allocation. Important symbols: `landlock_init_id()` and `landlock_get_id_range()`, stubbed out when `CONFIG_AUDIT` is off. Dependencies: none beyond consumers. Integration role: avoids pulling ID machinery into non-audit builds. Risks/study notes: only initialization is stubbed in non-audit mode; `landlock_get_id_range()` is unavailable there by design.
