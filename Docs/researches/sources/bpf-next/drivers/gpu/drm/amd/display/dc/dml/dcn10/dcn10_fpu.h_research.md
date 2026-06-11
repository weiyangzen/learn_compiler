# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.h

Source group: `group-001398-e55c814282cf`
Grouped report: `Docs/researches/groups/group-001398-e55c814282cf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.h`
- Purpose: minimal public declaration for the DCN10 FPU setup entry point.
- Important symbols: `void dcn10_resource_construct_fp(struct dc *dc);`
- Dependencies: implicit dependency on `struct dc` being visible before inclusion.
- Integration role: exposes the one sanctioned DCN10 FPU-manipulating constructor helper to the rest of the display stack.
- Risks: no local include of the `struct dc` definition, so include ordering matters.
- Study notes: this header is intentionally narrow; all interesting behavior is in the `.c` file and guarded by the FPU-usage contract documented there.
