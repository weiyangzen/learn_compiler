# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.c

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.c`
- Purpose: project-id-based PMO backend selector.
- Important symbols: `dml2_pmo_create`, plus dummy stutter callbacks used for projects that do not implement stage-5 optimization.
- Dependencies: DCN3 PMO backend, DCN4/FAMS2 PMO backend, shared PMO instance struct/function-pointer layout.
- Integration role: central construction point that decides which optimization engine backs `dml2_instance.pmo_instance`.
- Risks: some project IDs receive only partial callback initialization; callers must tolerate null PMO function pointers for unsupported phases.
