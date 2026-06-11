# Research: sources/elfutils/tests/run-allregs.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-allregs.sh`
Purpose: golden-output regression test for `${abs_builddir}/allregs -e`, validating register inventories extracted from many ELF/core fixtures across x86, x86_64, PowerPC 32/64, s390 32/64, SPARC 32/64, Alpha, ARM, AArch64, x32, m68k, and RISC-V. Key symbol is `regs_test()`, which writes stdin into `good.regs`, calls `testfiles`, then `testrun_compare` for each fixture; dependencies are `test-subr.sh`, `allregs`, and the listed `testfile*` artifacts. Integration role is ABI-facing: it locks down register names, numbering, classes, and bit widths exactly as elfutils reports them. Risks: extremely brittle to legitimate backend naming/order changes, hardcoded expected dumps are large and hard to review, and fixture regeneration is external (`run-readelf-mixed-corenote.sh` comments); study note: this file is effectively the architecture register schema corpus for `allregs`.
