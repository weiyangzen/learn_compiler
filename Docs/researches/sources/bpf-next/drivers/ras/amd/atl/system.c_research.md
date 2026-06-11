# Research: sources/bpf-next/drivers/ras/amd/atl/system.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/system.c`
- Purpose: discovers system-wide Data Fabric configuration once, including revision, ID masks/shifts, DRAM-hole base, map count, and special platform quirks.
- Important symbols: `get_df_system_info()` is the main initializer; `determine_df_rev()` chooses between legacy DF probing, DF4/DF4.5 probing, and PRM-only mode; `determine_node_id()` composes socket/die inputs into `ctx->node_id`.
- Revision logic is layered: pre-DF4 systems are inferred by probing older mask registers; DF4 vs DF4p5 is split using `DF_MINOR_REVISION`; special IDs set `socket_id_shift_quirk` or `heterogeneous`, with MI300 also calling `get_umc_info_mi300()`.
- Dependencies: `internal.h`, `reg_fields.h` masks, indirect DF register accessors, ACPI PRM APIs, and MI300 helpers in `umc.c`.
- Integration role: this file populates global `df_cfg`, which drives all later register decodes in `map.c`, address conversion in `umc.c`, and PRM fallback behavior.
- Risks: heavy dependence on global mutable state; `apply_node_id_shift()` rewrites masks/shifts in place, so later code must assume postprocessed values; failure to detect revision resets `df_cfg.rev` to `UNKNOWN` and can disable the software path.
- Study notes: the key mental model is that ATL first determines platform class here, then every later file branches on `df_cfg.rev` and `df_cfg.flags`.
