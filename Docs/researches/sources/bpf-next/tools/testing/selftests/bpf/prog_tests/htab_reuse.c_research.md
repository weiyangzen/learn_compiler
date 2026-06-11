# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/htab_reuse.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/htab_reuse.c`
Purpose: stresses hash-table element reuse under concurrent lookup/update/delete, including a torn-write consistency test with `BPF_F_LOCK`. Important symbols are `struct htab_val_large`, `locked_update_fn()`, `delete_update_fn()`, `locked_lookup_fn()`, and the start-barrier pipe used to release all threads together. Dependencies: `htab_reuse.skel.h`, pthreads, and maps with spin-lock-containing values. Risks/study notes: the second subtest targets a subtle race between locked replacement and delete+recreate; it only reports torn writes, not other consistency failures.
