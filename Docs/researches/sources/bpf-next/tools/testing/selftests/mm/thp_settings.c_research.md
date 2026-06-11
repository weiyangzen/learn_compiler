# Research: sources/bpf-next/tools/testing/selftests/mm/thp_settings.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/thp_settings.c`
Purpose: shared utility for reading, writing, saving, restoring, and stacking THP-related sysfs settings across the selftests. Important APIs are `thp_read_settings()`, `thp_write_settings()`, `thp_save_settings()`, `thp_restore_settings()`, `thp_supported_orders()`, `thp_shmem_supported_orders()`, and helpers for numeric/string sysfs parsing under `/sys/kernel/mm/transparent_hugepage/`. Dependencies are `vm_util.h`, `thp_settings.h`, procfs/sysfs I/O, and an internal settings stack. Risks/study notes: `read_num()` checks `read_file(...) < 0` even though `read_file()` returns `0` on failure, so error detection is inconsistent; `thp_pop_settings()` decrements the stack and then calls `thp_current_settings()`, which will abort when popping the last entry.
