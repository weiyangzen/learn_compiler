# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-add-bnd-prefix.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-add-bnd-prefix.s`
Purpose: tests automatic BND prefix insertion behavior under `-madd-bnd-prefix`. Important items: eligible branch/ret instructions, explicit `rep`/`repe` that should convert with warning, `repne` and existing `bnd` that should remain accepted, plus ineligible ops like `add` and `loop`. Integration role: assembler option behavior, not just mnemonic parsing. Risks/study notes: requires remembering this file’s meaning depends on command-line configuration outside the source.
