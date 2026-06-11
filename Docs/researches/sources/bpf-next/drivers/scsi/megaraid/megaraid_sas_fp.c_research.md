# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fp.c

Source group: `group-003234-2ca2f2b6edd4`
Grouped report: `Docs/researches/groups/group-003234-2ca2f2b6edd4_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fp.c`

- Purpose: fast-path RAID-map logic for MegaRAID logical-drive I/O. It translates logical blocks/stripes into physical disk/span/arm/block coordinates, prepares RAID context metadata, and maintains uneven-span and RAID1 load-balancing state.
- Important symbols/config:
  - `lb_pending_cmds` module param controls RAID1 mirror load-balance skew threshold.
  - `MR_PopulateDrvRaidMap()` copies firmware RAID-map variants (`dynamic`, `EXT`, legacy) into the driver-local `MR_DRV_RAID_MAP_ALL`.
  - `MR_ValidateMapInfo()` validates map size, converts capability fields to CPU endianness, refreshes `log_to_span` and load-balance tables.
  - `MR_BuildRaidContext()` is the central I/O path helper: computes rows/strips, region-lock bounds, fast-path eligibility, and optionally physical mapping.
  - `MR_GetPhyParams()` / `mr_spanset_get_phy_params()` compute PD handle, span/arm, and physical block; uneven-span helpers include `get_row_from_strip()`, `get_strip_from_row()`, `get_arm_from_strip()`.
  - `mr_update_span_set()` materializes span-set lookup tables from RAID-map quads; `get_updated_dev_handle()` applies RAID1 read load balancing.
- Dependencies visible here:
  - Heavy use of structs/constants from `megaraid_sas_fusion.h` and controller state in `struct fusion_context`.
  - Depends on adapter-family feature branches (`THUNDERBOLT_SERIES`, `INVADER_SERIES`, `VENTURA_SERIES`) and per-instance flags like `UnevenSpanSupport`, `r56_div_offload`.
  - Uses Linux endian helpers and `do_div` wrappers (`mega_mod64`, `mega_div64_32`).
- Integration role:
  - Serves as the mapping engine used by the fusion I/O builder in `megasas_build_ldio_fusion()`.
  - Produces `RAID_CONTEXT` / `RAID_CONTEXT_G35` fields consumed directly by firmware fast-path requests.
  - Maintains per-map derived state (`load_balance_info`, `log_to_span`) that other code treats as cached controller topology.
- Risks:
  - Division-by-zero checks only log and continue; callers rely on map validity to avoid bad arithmetic.
  - Sentinel handling uses unsigned return types with `-1U` / `-1ULL`, which is easy to misuse.
  - Correctness is sensitive to firmware-provided counts, quad ranges, endianness conversion, and adapter-family-specific rules.
  - Region-lock sizing and uneven-span row/strip transforms are intricate and likely regression-prone.
- Study notes:
  - Read in order: `MR_PopulateDrvRaidMap()` -> `MR_ValidateMapInfo()` -> `MR_BuildRaidContext()` -> `MR_GetPhyParams()` / uneven-span variants.
  - Track the split between even-span and uneven-span paths; the latter uses precomputed `LD_SPAN_INFO` rather than simple `rowDataSize`.
  - RAID1-specific behavior is spread across mirror selection, alternate device handles, and outstanding-command balancing.
