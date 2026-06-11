# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_siginfo.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_siginfo.c`
Races two threads repeatedly reassigning the same page between a permissive and restrictive pkey, then checks the faulting `siginfo` reports the restrictive key, not whichever update “won” elsewhere. Important symbols are `perm_pkey`, `rest_pkey`, `rights`, `fault_addr`, and the barrier-synchronized `protect()`/`protect_access()` pair; study focus is on kernel fault attribution under concurrent `pkey_mprotect()` churn.
