# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ne-convert.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ne-convert.s`
- Purpose: large coverage file for AVX-NE-CONVERT broadcast and conversion instructions, including bf16/half conversions, explicit `{evex}`/`{vex}`/`{vex3}` selectors, displacement-boundary comments, and mirrored Intel syntax.
- Dependencies/integration: stresses opcode naming variants (`x`/`y` suffixed forms), vector width rules, broadcast decorators, and both parsers; risk is maintainability because the file is highly repetitive and comments encode expected displacement behavior implicitly.
