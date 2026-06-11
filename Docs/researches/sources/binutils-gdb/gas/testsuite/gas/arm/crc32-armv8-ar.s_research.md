# Research: sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar.s`
Purpose: positive CRC32 coverage in ARM and Thumb, including `sp`. Important symbols/config: all width variants and some uses with `sp/r11/r12/r10`. Dependencies: CRC32 opcode support and accepted register-class rules. Integration role: shows `sp` is legal while `pc` is not. Risks/study: compare directly with bad file.
