# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-270-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-270-overflow.s`
Overflow test for signed lower-16 absolute relocation `:abs_g0_s:`. Two symbols are used so one can cross the signed range boundary. Integration role is negative diagnostic coverage. Risk/study: `_s` forms are signed and therefore stricter than plain `g0`.
