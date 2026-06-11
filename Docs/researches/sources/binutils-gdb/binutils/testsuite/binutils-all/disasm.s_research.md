# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/disasm.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/disasm.s`
Purpose: disassembly-symbol-boundary fixture with function and non-function symbols sharing contiguous text. It defines explicit `.type`/`.size` for some labels but not others.

Important symbols/configuration: `start_of_text`, `func`, `global_non_func_sym`, `local_non_func_sym`, `next_func`; literals `.long 1`..`.long 5`; function sizes for `start_of_text`, `func`, `next_func`. The placement of non-function symbols inside `func`’s range is deliberate.

Integration role: tests how disassemblers infer function extents and annotate symbols when text contains mixed symbol kinds. It is useful for deciding whether symbol type or section position drives output.

Risks/study notes: boundary handling is subtle; tools that stop at every symbol will disagree with those honoring `.size`.
