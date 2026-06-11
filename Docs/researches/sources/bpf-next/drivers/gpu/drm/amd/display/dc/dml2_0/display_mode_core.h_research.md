# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.h`
- Public DML1/legacy core API: mode support checks, mode programming, bandwidth helpers, row-height calculation, and a large accessor surface over computed results stored in `display_mode_lib_st`.
- Key entry points are `dml_mode_support`, `dml_mode_programming`, `dml_mode_support_ex`, and lower-level `dml_core_*` routines. `dml_get_return_bw_mbps*` exposes SOC-bandwidth calculations independent of full mode programming.
- The accessor macros `dml_get_var_decl` and `dml_get_per_surface_var_decl` generate a stable query API for global/per-surface outputs like watermarks, clocks, swath sizes, DET sizing, TTU timing, and DCC settings.
- Dependency surface is narrow but important: it depends entirely on the data model in `display_mode_core_structs.h`, especially `display_mode_lib_st`, SOC/IP tables, enums, and display config structs.
- Risks: this header is effectively ABI-like because many generated getter names encode internal result fields; duplicated declarations for `dml_get_urgent_latency` appear multiple times, which is harmless in C but signals maintenance drift. `dml_mode_programming(..., bool call_standalone)` mixes `bool` with the DML typedef family, so callers must match kernel/C environment expectations.
- Study note: treat this as the contract layer; the real algorithmic state lives in `mode_support_st`/`mode_program_st` in the structs header.
