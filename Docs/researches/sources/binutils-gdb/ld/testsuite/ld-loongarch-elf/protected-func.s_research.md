# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/protected-func.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/protected-func.s`
Purpose: Checks `STV_PROTECTED` function treatment in shared objects. Important symbols/config: protected function `x`, `_start`, `la.got $a0, x`, data pointer `p: .quad x`. Integration/risk/study: comments say both GOT and pointer data should become non-preemptible `R_LARCH_RELATIVE`; this file supplies both reference forms.
