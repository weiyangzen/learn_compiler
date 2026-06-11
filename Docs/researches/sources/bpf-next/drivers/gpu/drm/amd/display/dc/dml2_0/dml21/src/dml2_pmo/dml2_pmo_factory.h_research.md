# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_factory.h`
- Purpose: factory declaration for creating a PMO instance from a `dml2_project_id`.
- Important symbols: `dml2_pmo_create`.
- Dependencies: shared type headers only.
- Integration role: included by top-level initialization code.
- Risks/study notes: simple interface; backend capabilities are implicit in function-pointer population, not expressed in the type system.
