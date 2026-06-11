# Research: sources/binutils-gdb/gas/testsuite/gas/arm/neon-const.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-const.s`
Large positive constant-parsing test for `vmov.f32` immediate encodings, covering the full legal modified-float immediate space, including negative zero and negative values, plus one `vmov.i64` all-ones case. This is primarily an encoder test: it ensures the assembler’s constant recognizer maps only the architecturally encodable float literals.
