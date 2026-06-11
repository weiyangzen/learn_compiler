# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.h`
Purpose: CSC register offsets/macros and prototype for `sun8i_csc_config()`. Integration is between mixer/layer code and CSC programming.
Study notes: `CCSC_*_LAYOUT` offsets are central because the mixer family reuses CSC units with different MMIO placement.
