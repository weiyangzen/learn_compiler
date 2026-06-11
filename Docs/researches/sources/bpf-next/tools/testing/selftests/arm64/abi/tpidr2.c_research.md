# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/tpidr2.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/tpidr2.c`
Purpose: nolibc test for TPIDR2 defaulting, persistence across sleep, and behavior across `fork()` and raw `clone()`. Important symbols are `set_tpidr2()`, `get_tpidr2()`, `write_*` test helpers, `sys_clone()`, and the `/proc/sys/abi/sme_default_vector_length` existence check used as an SME proxy. Integration role: validates one of the newer arm64 thread-pointer ABI surfaces without libc interference; risks are unusual pass/fail encoding in child exit statuses and dependence on `/proc` as a feature probe instead of hwcaps. Study note: CLONE_VM is used specifically to verify that a new thread-like task starts with TPIDR2 cleared.
