# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.h`
Purpose: thin public declaration for rate-control calculation. Important symbols: inclusion of `dml/dsc/rc_calc_fpu.h` and prototype `calc_rc_params`. Integration role: exposes the RC math interface to DSC config code while hiding implementation details. Study note: real data structures such as `struct rc_params` come from the included DML header, not from this directory.
