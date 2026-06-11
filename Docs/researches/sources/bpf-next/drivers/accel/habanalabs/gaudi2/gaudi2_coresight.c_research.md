# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c

Source group: `group-000984-5a02df836762`
Grouped report: `Docs/researches/groups/group-000984-5a02df836762_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`
- Purpose: programs Gaudi2 CoreSight/debug infrastructure for user debug operations: STM, ETF, ETR, FUNNEL, BMON, and SPMU, and masks out debug blocks that correspond to fused-off/binned hardware units.
- Important symbols/config:
  - Static MMIO lookup tables `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, `debug_spmu_regs` map CoreSight enum IDs to hardware base addresses. Entries set to `0` are treated as absent/stubbed.
  - `struct component_config_offsets` and the `*_binning_cfg_table` arrays define, per logical unit, which funnel/ETF/STM/SPMU/BMON entries belong to it so disabled units can be nulled out at init.
  - `gaudi2_coresight_timeout()` centralizes polling; PLDM mode stretches timeouts via `GAUDI2_PLDM_CORESIGHT_TIMEOUT_USEC`.
  - `gaudi2_config_*()` functions implement unit-specific sequencing, including unlock, stub detection, register programming, and optional output capture on disable for ETR/SPMU.
- Dependencies:
  - Uses offset macros from `gaudi2_coresight_regs.h`, topology/capability enums from `gaudi2P.h`, and generic Habanalabs helpers/macros such as `RREG32`, `WREG32`, `RMWREG32`, `hl_poll_timeout`, `hl_mem_area_inside_range`, `FIELD_PREP`.
  - Consumes UAPI debug payload types like `struct hl_debug_params_*` and opcodes like `HL_DEBUG_OP_STM`.
- Integration role:
  - `gaudi2_debug_coresight()` is the dispatcher called from the generic debug path.
  - `gaudi2_coresight_init()` consumes `hdev->asic_prop.*_enabled_mask` values to zero out debug register bases for disabled TPC/DEC/HBM/HMMU/XBAR/EDMA units, making later user requests harmless no-ops.
  - `gaudi2_halt_coresight()` is a reset/shutdown helper that disables ETFs and ETR.
- Risks:
  - The entire implementation depends on correct parallel ordering between enums and the large base-address arrays; a single enum drift breaks the wrong unit.
  - Zero-as-missing is overloaded for both real “not present” components and intentionally masked components; this avoids access but can hide misconfiguration.
  - Stub detection in PLDM mode relies on reads returning `0x0` from specific registers. If real hardware can legally return zero there, valid units would be skipped.
  - `gaudi2_etr_validate_address()` gates ETR buffers differently depending on `HW_CAP_PMMU`; mistakes in capability bring-up could wrongly reject or accept addresses.
  - `gaudi2_config_spmu()` interprets the caller’s output buffer layout as `[events..., overflow, cycle_count]`; callers must size it carefully.
- Study notes:
  - The repeated enable/disable patterns show the expected lifecycle for each CoreSight block.
  - `gaudi2_coresight_set_disabled_components()` is the key binning mechanism: it mutates global lookup tables once rather than branching on every later access.
