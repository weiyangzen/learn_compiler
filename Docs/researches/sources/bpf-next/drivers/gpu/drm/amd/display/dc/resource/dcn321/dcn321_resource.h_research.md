# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.h

Source group: `group-001444-c2c816c6fc65`
Grouped report: `Docs/researches/groups/group-001444-c2c816c6fc65_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.h`
- Purpose: thin public header for the DCN3.2.1 resource pool.
- Important symbols/config: `TO_DCN321_RES_POOL`, external DML descriptors `dcn3_21_ip` / `dcn3_21_soc`, `struct dcn321_resource_pool`, and `dcn321_create_resource_pool()`.
- Dependencies: only `core_types.h` directly, but it exists to pair with the much larger implementation in `dcn321_resource.c`.
- Integration role: variant selector/header boundary for code that wants a DCN321-specific resource pool while still working through the generic `resource_pool` base type.
- Risks: minimal locally; most behavior lives in the `.c`. The header intentionally exposes little beyond construction and DML-model globals.
- Study notes: treat it as the DCN321 entry point and type tag rather than a source of policy.
