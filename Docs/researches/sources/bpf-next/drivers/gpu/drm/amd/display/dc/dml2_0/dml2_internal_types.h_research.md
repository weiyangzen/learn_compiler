# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_internal_types.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_internal_types.h`
- Purpose: DML2 wrapper-internal context and scratch definitions for the DC-facing layer, including architecture split between legacy v20 and DML2.1 v21.
- Important symbols: `dml2_context`, `dml2_dml_to_dc_pipe_mapping`, `dml2_wrapper_scratch`, `dml21_wrapper_scratch`, `dml2_pipe_combine_scratch`, `enum dml2_architecture`.
- Dependencies: DC types, display mode core headers, wrapper/policy headers, public `dml_top.h`, and DML2.1 wrapper types.
- Integration role: state hub for wrapper/resource-management code; carries mapping tables from DML objects to DC stream/plane IDs and holds both legacy and new-programming working sets.
- Risks: fixed `__DML2_WRAPPER_MAX_STREAMS_PLANES__ == 6` and many parallel validity arrays require disciplined indexing; unionized `v20`/`v21` context makes architecture misuse easy.
- Study notes: when reading `dml2_dc_resource_mgmt.c`, this header explains where mapping tables, architecture mode, callbacks, and v21 programming data come from.
