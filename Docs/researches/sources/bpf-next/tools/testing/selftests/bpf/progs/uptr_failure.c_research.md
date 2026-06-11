# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_failure.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_failure.c`
Purpose: negative verifier coverage for `uptr` fields in task storage values. Important symbols: task-storage map `datamap`, several failing programs (`uptr_write`, `uptr_write_nested`, `uptr_no_null_check`, `uptr_kptr_xchg`, `uptr_obj_new`), and `struct value_type` from `uptr_test_common.h`. Dependencies/integration: uses task storage, `bpf_kptr_xchg()`, and `bpf_obj_new/drop()`. Risks/study: main rules are “cannot store to uptr”, “must NULL-check before dereference”, and “uptr is not a kptr”.
