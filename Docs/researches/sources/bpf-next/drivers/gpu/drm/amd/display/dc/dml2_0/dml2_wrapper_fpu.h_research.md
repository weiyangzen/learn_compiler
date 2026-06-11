# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper_fpu.h`
- Purpose: declares FPU-side initialization helpers for IP, SOC bounding box, and SOC states.
- Important symbols: `initialize_dml2_ip_params`, `initialize_dml2_soc_bbox`, `initialize_dml2_soc_states`.
- Dependencies: only forward declarations plus `os_types.h`.
- Integration role: used by the non-FPU wrapper to hide whether initialization comes from native hardcoded tables or translated DC tables.
- Risks: minimal by itself; behavior is entirely in the `.c`.
- Study notes: this header is a thin split for the floating-point-capable implementation path.
