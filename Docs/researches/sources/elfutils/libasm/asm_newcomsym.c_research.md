# Research: sources/elfutils/libasm/asm_newcomsym.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/asm_newcomsym.c`
Purpose: defines COMMON symbols with size and alignment. Important symbols: sentinel section `__libasm_com_scn`, `asm_newcomsym`. Dependencies: same pattern as `asm_newabssym.c`. Integration role: supports uninitialized common storage semantics in emitted objects or text assembly. Risks/study notes: it has the same lock-leak-on-`malloc`-failure pattern as `asm_newabssym`; binding/type are hardcoded to global object symbols.
