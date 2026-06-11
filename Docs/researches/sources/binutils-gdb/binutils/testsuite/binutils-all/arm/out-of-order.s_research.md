# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arm/out-of-order.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arm/out-of-order.s`
Purpose: ARM counterpart to the AArch64 out-of-order section-layout testcase. It places code/data in several custom sections and defines `v1` with type/size metadata.

Important symbols/configuration: `.arm` mode, sections `.func1`, `.func2`, `.func3`, `.global`, `.rodata`, and explicit `.word 0` fillers. Uses `%progbits` syntax instead of AArch64’s `@progbits`.

Integration role: checks ARM-target section/symbol ordering and objdump/readelf behavior on noncanonical layout. Cross-architecture parity with the AArch64 case matters.

Risks/study notes: same main concern as the AArch64 version: exact object metadata, not execution.
