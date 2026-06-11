# Research: sources/binutils-gdb/sim/testsuite/sh/pclr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pclr.s`
Purpose: checks DSP `pclr` clearing operations plus a paired `pmuls` issue case. Important symbols are direct register zeroing assertions and conditional execution via `dct`/`dcf`. Risk: data-path coverage is narrow, but control-gating coverage is good.
