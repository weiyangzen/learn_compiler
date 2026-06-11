# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc-dso.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc-dso.s`
Purpose: Large matrix for TLS descriptor, GD, and IE model interactions inside a DSO. Important symbols/config: global/local/hidden TLS vars `gl*`, `lo*`, `hd*`, functions `fun_gl1`, `fun_lo`, `fun_external`, `fun_hidden`, macros `la.tls.gd/ie/desc`. Integration/risk/study: comments define expected transformations between models; this is the main study file for LoongArch TLSDESC relaxation policy.
