# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.h`
- Public FPU-path API for DML2.1 init/reinit, validation, and mcache programming preparation.
- The comments clarify the split between support-only validation and full programming, and explicitly call out concurrency limits for `dml21_validate`.
- Integration role: DC code needing actual DML execution, not just allocation, includes this header.
- Risks: the concurrency note matters because the implementation mutates shared `dml2_context` scratch/programming state; callers must not treat validation as reentrant on the same context.
- Study note: this header is the concise contract for the whole DML2.1 runtime path.
