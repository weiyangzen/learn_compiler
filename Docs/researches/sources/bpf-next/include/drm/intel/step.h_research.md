# Research: sources/bpf-next/include/drm/intel/step.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/step.h`
Defines a symbolic Intel stepping enum using macro expansion for `A0` through `J3`, plus `STEP_NONE`, `STEP_FUTURE`, and `STEP_FOREVER`. It has no heavy dependencies and integrates as a shared vocabulary for GT/display stepping logic; the study note is that the header explicitly says symbolic values may not match hardware naming, so consumers should treat it as an abstraction rather than a raw fuse/ID encoding.
