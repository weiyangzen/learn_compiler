# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-egpr.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-egpr.s`
Positive test showing existing EVEX instructions can use APX EGPRs in dest-mem, src-mem, dest-reg, src-reg, broadcast, SAE, masking, and disp8 contexts; role is integration coverage between EVEX and extended GPRs; risk is template selection on dual-encoded instructions like `vmovq`.
