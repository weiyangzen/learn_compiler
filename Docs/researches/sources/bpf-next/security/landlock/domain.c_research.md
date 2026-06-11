# Research: sources/bpf-next/security/landlock/domain.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/domain.c`
Purpose: audit-only domain metadata construction plus compressed deny-mask encoding helpers and tests. Important symbols: `get_current_exe()`, `get_current_details()`, `landlock_init_hierarchy_log()`, `get_layer_deny_mask()`, and `landlock_get_deny_masks()`. Dependencies: kernel path/mm/task APIs, `domain.h`, `id.h`, and `access.h`. Integration role: populates `landlock_hierarchy` audit fields at domain creation and computes per-optional-access youngest-denying layer info later reused by file-open/file-op audit logging. Risks/study notes: deny-mask logic currently hardcodes `_LANDLOCK_ACCESS_FS_OPTIONAL`; comments explicitly say new object types would require redesign.
