# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movdir64b-reg.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movdir64b-reg.s`
Purpose: negative register-width checks for `movdir64b`. Important items: 32-bit base with 64-bit dest and vice versa, mirrored in Intel syntax. Integration role: operand-size legality rejection. Risks/study notes: isolates the width rule from the broader valid matrix in `x86-64-movdir.s`.
