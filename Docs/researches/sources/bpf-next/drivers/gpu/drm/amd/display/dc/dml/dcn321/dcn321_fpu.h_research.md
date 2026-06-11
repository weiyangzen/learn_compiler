# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.h`
Minimal export surface for DCN321 FPU setup: it only declares `dcn321_update_bw_bounding_box_fpu()`. Its integration role is to let higher DC code refresh DML bounding boxes from runtime clock/bios data without exposing the helper machinery. The main note is how narrow the public API is relative to the large policy implementation, which makes the `.c` file the real place to study behavior.
