# Research: sources/binutils-gdb/gas/testsuite/gas/i386/dwarf4-line-1.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/dwarf4-line-1.s`
Purpose: line-file table test involving preprocessor-like `#APP/#NO_APP` markers and multiple `.file` directives. It switches file numbers between `foo.c` and `foo.h`, so integration focus is DWARF4 line-file bookkeeping rather than code generation. Risk is incorrect file-index tracking after inline-asm-style markers.
