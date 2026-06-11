# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.h`
- Purpose: declarations for SOC15 top initialization and exported mcache helpers.
- Important symbols: `dml2_top_soc15_initialize_instance`, `dml2_top_mcache_*`, `dml2_top_soc15_build_mcache_programming`.
- Dependencies: shared internal types.
- Integration role: public internal interface for the SOC15 top backend and mcache programming path.
- Risks/study notes: header exposes helper-level APIs, so other code may depend directly on SOC15 mcache behavior.
