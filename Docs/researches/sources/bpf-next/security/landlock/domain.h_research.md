# Research: sources/bpf-next/security/landlock/domain.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/domain.h`
Purpose: defines domain hierarchy objects, audit metadata, and hierarchy refcounting/destruction helpers. Important symbols: `enum landlock_log_status`, `struct landlock_details`, `LANDLOCK_PATH_MAX_SIZE`, `struct landlock_hierarchy`, `landlock_get_deny_masks()`, `landlock_init_hierarchy_log()`, `landlock_free_hierarchy_details()`, `landlock_get_hierarchy()`, and `landlock_put_hierarchy()`. Dependencies: core kernel PID/path/refcount/slab headers plus `access.h` and `audit.h`. Integration role: represents ancestry between stacked rulesets, supports ptrace/scope comparisons, and ties audit lifecycle logging to hierarchy refcount teardown. Risks/study notes: `landlock_put_hierarchy()` logs deallocation during recursive parent cleanup, so misuse of hierarchy ownership would distort audit lifetime records.
