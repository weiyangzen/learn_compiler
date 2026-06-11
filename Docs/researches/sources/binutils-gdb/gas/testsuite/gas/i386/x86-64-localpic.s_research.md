# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-localpic.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-localpic.s`
Purpose: tests GOTPCREL references to local and absolute symbols. Important items: `foo@GOTPCREL`, `bar@GOTPCREL`, use of unusual `%r26`, local assignment `bar = 0xfffffff0`, and a local object `foo`. Integration role: relocation emission and register-number acceptance. Risks/study notes: mixes PIC relocation syntax with APX-era extended register naming.
