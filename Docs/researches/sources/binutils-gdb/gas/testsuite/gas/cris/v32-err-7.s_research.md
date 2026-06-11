# Research: sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-7.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-7.s`
Purpose: `lapcq` out-of-range negative test under `--march=v32 --emulation=criself`. `a` and `x` are separated by `.space 30`, forcing both self and forward references beyond the 4-bit unsigned form. Study note: very tight range-specific diagnostic harness.
