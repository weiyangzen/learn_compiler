# Research: sources/binutils-gdb/gas/testsuite/gas/mips/comdat-reloc.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/comdat-reloc.s`
COMDAT relocation test with two grouped text sections: `foo` and `bar`, both keyed on `bar`, with `%got(foo)` and `%lo(foo)` references inside `bar`. This checks that relocations against COMDAT function symbols are emitted correctly in grouped sections, especially under `.abicalls` and `.cpload`.
