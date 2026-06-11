# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.h

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.h`
- Purpose: exposes the DCE11.0 resource-pool API and a small amount of type glue to the rest of DC.
- Important symbols/config: `TO_DCE110_RES_POOL` casts from generic `resource_pool`; `struct dce110_resource_pool` is just a thin wrapper around `resource_pool`; exported entry points are `dce110_resource_build_pipe_hw_param()`, `dce110_create_resource_pool()`, and `dce110_find_first_free_match_stream_enc_for_link()`.
- Dependencies: includes `core_types.h` and forward-declares `struct dc`/`struct resource_pool`; consumers are expected to know the generic DC resource model.
- Integration role: this header lets other generations reuse DCE11 helpers, especially `dce110_resource_build_pipe_hw_param()` and the stream-encoder selection helper.
- Risks: the thin wrapper means almost all semantics live in the `.c`; callers must already respect generic pool lifetime and object ownership rules.
- Study notes: this header shows how AMD’s generation-specific resource files usually expose only constructor and helper entry points, keeping implementation detail private.
