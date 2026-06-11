# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protected-data.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protected-data.s`
Protected data access test. Defines protected global object `var` and function `getaddr` that loads `var` via GOT. Integration role is checking whether protected data still goes through GOT or can bind locally in the chosen link mode. Study note: data symbol visibility is the central variable.
