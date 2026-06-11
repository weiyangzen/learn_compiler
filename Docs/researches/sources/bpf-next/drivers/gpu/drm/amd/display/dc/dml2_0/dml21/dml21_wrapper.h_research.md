# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.h`
- Public wrapper API for DML2.1 context lifecycle plus two exposed data containers: external SOC/IP overrides and per-plane MALL/mcache allocation description.
- Important exported structs:
  - `socbb_ip_params_external`: tooling/debug path for injecting external SOC bounding-box and IP capability data.
  - `dc_mcache_params`: driver-facing mcache allocation summary including validity, dedicated-MALL requirements, sharing rules, and x-offset partition tables.
- Integration role: this header is the top-level DC-facing entry point for creating/copying a DML2.1 context and interpreting certain programming outputs.
- Risks: `dc_mcache_params` layout is effectively driver ABI within the display stack; the slice-offset semantics are subtle and must stay synchronized with whatever programs HUBP mcache registers.
- Study note: the long comment on `mcache_x_offsets_plane*` is valuable; it explains the slice/wrap model better than the implementation files do.
