# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-no-got.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-no-got.s`
Purpose: simple PLT call/jump file without GOT loads. Important items: function symbol `foo`, `jmp bar@PLT`, `call bar@PLT`. Integration role: relocation emission for direct PLT references. Risks/study notes: very small but useful in PIC/linker interaction testing.
