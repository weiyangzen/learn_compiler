# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-301.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-301.s`
GOTOFF relocation test using a runtime-computed GOT base from `.Lgot` and `movk #:gotoff_g0_nc:` against `global*`. Integration role is emitting local-GOT-offset relocation slices. Risk/study: combines literal `.dword _GLOBAL_OFFSET_TABLE_ - .` with dynamic register computation.
