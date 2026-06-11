# Research: sources/binutils-gdb/gdb/features/loongarch/base32.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/base32.xml`
Declarative LoongArch 32-bit core-register schema with `r0`-`r31`, `orig_a0`, `pc`, and `badv`. Pointer semantics are expressed through `code_ptr`/`data_ptr`, which affects how GDB prints and reasons about addresses. Integration is as a reusable included feature for LoongArch target descriptions; study note is that only architectural core state is present here, so FP/vector/extension state must come from sibling features.
