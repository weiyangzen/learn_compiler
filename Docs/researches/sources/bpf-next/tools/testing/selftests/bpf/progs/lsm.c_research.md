# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lsm.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm.c`
Purpose: broad LSM helper/map smoke test. It defines many map types, rejects stack-page `mprotect` for `monitored_pid`, uses a sleepable `bprm_committed_creds` hook to exercise `bpf_copy_from_user()` plus lookups on array/hash/LRU/per-CPU/maps-in-maps, includes a minimal `lsm/task_free`, and tests `bpf_copy_from_user()` syscall semantics in an fentry program. Integration role: this is the general “LSM programs can use these helpers/maps” reference file.
