# Research: sources/binutils-gdb/gas/testsuite/gas/arm/branch-reloc.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/branch-reloc.s`
Purpose: comprehensive nonlocal branch relocation test with mode switching. Important symbols/config: global ARM/Thumb symbols across `.text` and `.section foo,"ax"`, many `bl`/`blx` combinations. Dependencies: relocation kind selection for ARM↔Thumb and local/global symbols. Integration role: high-value linker/ABI regression for call relocations and addends. Risks/study: section split avoids objdump symbol-address ambiguity, per comment.
