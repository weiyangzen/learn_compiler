# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top.h`
- Top-level public DML2 API declaration header.
- Exposes the four core operations:
  - `dml2_get_instance_size_bytes`
  - `dml2_initialize_instance`
  - `dml2_check_mode_supported`
  - `dml2_build_mode_programming`
  - `dml2_build_mcache_programming`
- Dependency is just `dml_top_types.h`, making this the clean public façade over the much larger internal type graph.
- Integration role: every wrapper layer ultimately funnels through these entry points; this is the most stable DML2 contract visible in the subset.
- Risks: all APIs use in/out aggregate structs, so semantic versioning depends on struct layout compatibility in `dml_top_types.h`.
- Study note: the comments define the intended separation between feasibility, full programming, and post-programming mcache generation.
