# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.h`
- Header for the DML2.1 utility/orchestration helpers: lookup, pipe programming, phantom handling, FAMS2 building, and format helpers.
- It forward-declares DC/DML types to avoid broad include coupling and is used by both non-FPU and FPU wrapper code.
- Integration role: shared operational surface for wrapper logic that must convert DML programming into live DC resource programming.
- Risks: like the translation header, some prototypes rely on include-order availability of DML2 types not declared locally.
- Study note: function grouping here reflects the DML2.1 post-processing pipeline: identify pipes, program them, then handle phantoms/FAMS2.
