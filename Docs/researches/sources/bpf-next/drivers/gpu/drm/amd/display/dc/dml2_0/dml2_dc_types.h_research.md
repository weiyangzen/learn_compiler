# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_types.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_types.h`
- Purpose: wrapper include layer for DC-owned types when DML2 is built inside DC.
- Important symbols: none beyond included type providers (`resource.h`, `core_types.h`, `dc_state_priv.h`, etc.).
- Dependencies: DC internal headers.
- Integration role: isolates DML2 code from directly naming DC include sets elsewhere.
- Risks/study notes: this is build-environment glue; portability depends on these DC headers matching the expectations of the wrapper/internal types.
