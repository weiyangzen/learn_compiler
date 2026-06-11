# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.h`
Public DML library interface: it defines `enum dml_project`, the dual-signature `struct dml_funcs`, and `struct display_mode_lib`, which carries the active IP/SOC tables, VBA state, logger, and per-pipe cache. This header is the type-level integration hub tying together shared structs, enums, and generation-specific implementations. The main study point is the coexistence of legacy and DCN32-specific callback slots, which pushes version-awareness into callers and makes mis-dispatch a realistic maintenance risk.
