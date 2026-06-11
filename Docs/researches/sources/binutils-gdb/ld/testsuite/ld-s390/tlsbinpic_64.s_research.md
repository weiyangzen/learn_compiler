# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbinpic_64.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbinpic_64.s`
Purpose: 64-bit counterpart to `tlsbinpic.s`, extending the same GD/LD/IE cases to s390x and adding `larl`-based `@indntpoff` access forms. Integration role: stresses 64-bit TLS relocation lowering and optimization in PIC shared code. Risk/study note: one visible detail is `sl2` used in an IE->LE local case, so exact symbol selection matters in expected output.
