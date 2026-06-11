# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it.s`
Purpose: acceptance of `IT` in ARM mode on old arch. Important symbols/config: `.arch armv4`, ARM-mode `it eq`, `moveq`. Dependencies: unified syntax handling allowing IT even in ARM mode for assembler compatibility. Integration role: regression for parser permissiveness. Risks/study: counterintuitive because IT is Thumb-only architecturally; this is syntax acceptance oriented.
