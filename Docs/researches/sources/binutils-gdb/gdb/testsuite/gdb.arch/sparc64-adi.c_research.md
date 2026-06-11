# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc64-adi.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc64-adi.c`
Purpose: sparc64 Application Data Integrity testcase that sets ADI tags on shared memory, mmap memory, and heap memory, then triggers a version-mismatch trap. Important dependencies are many Solaris/SPARC APIs plus `adi.h`, `mprotect(..., PROT_ADI)`, `adi_set_version`, and `adi_clr_version`; risks include visible likely copy/paste issues where `mprotect` uses `shmaddr` instead of `maddr`/`haddr`, but for study the key point is that the final unversioned store is intentionally faulting.
