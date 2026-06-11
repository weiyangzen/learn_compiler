# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_exec_prot.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_exec_prot.c`
Comprehensive execute-protection test using PowerPC memory protection keys: it allocates exec-only pkeys, exercises read/write/execute against a code page, and uses `SIGSEGV` to distinguish `SEGV_ACCERR` from `SEGV_PKUERR` while restoring AMR/IAMR-derived permissions. Dependencies are `pkeys.h` syscalls/helpers and signal metadata extraction; risk lies in subtle multi-fault sequences, especially for write attempts that can trigger both pkey and access faults.
