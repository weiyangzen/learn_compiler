# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-inval-1.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-inval-1.s`
Purpose: rejects illegal uses of the `bnd` prefix. Important items: `bnd` on `add`, `stosw`, `loop`, `jrcxz`, plus Intel syntax mirrors. Integration role: MPX prefix legality checker. Risks/study notes: central rule is that only a small branch/control-transfer subset accepts BND.
