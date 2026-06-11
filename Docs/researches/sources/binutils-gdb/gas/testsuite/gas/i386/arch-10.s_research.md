# Research: sources/binutils-gdb/gas/testsuite/gas/i386/arch-10.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-10.s`
Shared `-march=` feature matrix covering many ISA families from `cmove`/`clflush`/`syscall` through AVX, AES, PCLMUL, FMA, MOVBE, EPT, RDTSCP, PadLock, BMI/TBM, and `monitor`. Its integration role is to map arch-option handling against a broad cross-feature sample; the risk is that one file exercises many independent gate tables, so failures can be broad but nonlocal.
