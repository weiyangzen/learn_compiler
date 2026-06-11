# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lsm.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lsm.c`
LSM program-type contract tests for return-value ranges, disabled hooks, and nullable hook arguments. Important symbols are the `lsm/...` section names, errno/bool/void return tests, disabled-hook cases, and the `BPF_PROG` C tests proving `file` is nullable in `lsm/mmap_file`. Integration role is program-type ABI validation; the main risk is kernel-side hook metadata changing and invalidating expected verifier constraints.
