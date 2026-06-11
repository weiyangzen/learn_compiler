# Research: sources/binutils-gdb/gas/testsuite/gas/arm/unpredictable.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/unpredictable.s`
Raw-word corpus of architecturally unpredictable encodings, each annotated with its decoded instruction (`ldm*`, `ldr*`, `mla`, `mrs`, `mul`, `smull/umull`, `swp`, etc.), ending with a `nop` marker. It bypasses the parser and targets disassembly/diagnostic treatment of already-encoded unpredictable instructions.
