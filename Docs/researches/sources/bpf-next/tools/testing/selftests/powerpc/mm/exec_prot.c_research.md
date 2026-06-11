# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/exec_prot.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/exec_prot.c`
Tests execute-only and non-executable mappings using plain `mprotect`: it builds a page of PPC instructions (`TRAP`, NOPs, `BLR`), installs `SIGSEGV`/`SIGTRAP` handlers, then verifies read/write/execute faults and successes across permission combinations. Dependencies are `pkeys.h` for optional `SEGV_PKUERR` acceptance and Radix capability checks; risk is heavy reliance on signal-driven permission restoration and GNU semantics where `PROT_EXEC` implies readable code pages.
