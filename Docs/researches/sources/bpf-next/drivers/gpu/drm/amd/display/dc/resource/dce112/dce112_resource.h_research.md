# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.h

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.h`
- Purpose: publishes DCE11.2 constructor and validation entry points.
- Important symbols/config: exports `dce112_create_resource_pool()`, `dce112_validate_with_context()`, `dce112_validate_bandwidth()`, and `dce112_add_stream_to_ctx()`.
- Dependencies: only includes `core_types.h`; implementation details stay in the `.c`.
- Integration role: this header allows higher-level DC code or nearby generations to call DCE11.2-specific context assembly and bandwidth logic.
- Risks: `dce112_validate_with_context()` is declared here but not shown in the provided source, so its contract cannot be confirmed from this subset alone.
- Study notes: the extra declarations compared with `dce110_resource.h` suggest DCE11.2 started exposing more validation helpers directly to outside callers.
