# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/out-of-order.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/out-of-order.s`
Purpose: AArch64 layout testcase with multiple executable sections emitted in nontrivial order plus data/rodata sections. It defines a function symbol `v1` with explicit `.type`/`.size`.

Important symbols/configuration: custom sections `.func1`, `.func2`, `.func3`, `.global`; trailing `.word 0` sentinels; `.xword` data and `.rodata` content. It depends on assembler/linker preserving section metadata and symbol sizes.

Integration role: likely tests objdump/readelf behavior when functions/sections are not in canonical order and when executable/data sections interleave in unusual ways. Explicit size on `v1` is important for function-boundary detection.

Risks/study notes: no control-flow complexity; the main study point is emitted ELF section/symbol metadata rather than instruction semantics.
