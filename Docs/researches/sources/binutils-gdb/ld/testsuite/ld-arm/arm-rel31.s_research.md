# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel31.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel31.s`
ARM `R_ARM_REL31` relocation test using `.rel31` directives in custom sections `.before` and `.after`. It references `foo` and `_start` with base values `0` and `1`. Integration role is explicit relocation-format testing. Risk/study: this is assembler-directive driven, not instruction driven.
