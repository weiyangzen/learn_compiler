# Research: sources/elfutils/libasm/asm_addint64.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/asm_addint64.c`
Purpose: 64-bit signed integer emission specialization of the integer template. Important config: `SIZE 64`. Dependencies/integration/risk: same template-based pattern as the other sized signed emitters; especially relevant because the 64-bit text path in the template emits two `.long` directives.
