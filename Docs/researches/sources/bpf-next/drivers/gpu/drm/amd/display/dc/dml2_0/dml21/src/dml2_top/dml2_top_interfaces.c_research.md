# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_interfaces.c

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_interfaces.c`
- Purpose: public top-interface shims for instance sizing, initialization, mode support, and programming generation.
- Important symbols: `dml2_get_instance_size_bytes`, `dml2_initialize_instance`, `dml2_check_mode_supported`, `dml2_build_mode_programming`, `dml2_build_mcache_programming`.
- Dependencies: `dml2_top_soc15_initialize_instance` for all visible supported projects; instance function-pointer table for later calls.
- Integration role: stable entry layer above project-specific top implementations.
- Risks: only the SOC15 path is wired in the visible code; legacy top initialization exists as a declaration elsewhere but is not selected here.
