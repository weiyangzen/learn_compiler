# Research: sources/binutils-gdb/gas/testsuite/gas/i386/code64.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/code64.s`
Purpose: minimal 64-bit mode test using `.code64` and `movabs`. It checks memory/immediate forms with `%al` and `%rax`, integrating with mode switching and absolute-immediate parsing. Risk is operand-size interpretation of `movabs` across operand widths.
