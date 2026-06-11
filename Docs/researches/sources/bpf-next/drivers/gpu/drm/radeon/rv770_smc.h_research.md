# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.h

Source group: `group-001795-1e902dcba635`
Grouped report: `Docs/researches/groups/group-001795-1e902dcba635_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.h`
Defines the packed ABI/layout shared between the host driver and RV7xx SMC firmware, plus the public SMC helper prototypes used by the rest of the Radeon DPM code.

Important symbols/configuration:
- `#pragma pack(push, 1)` makes all table/level structures byte-packed, which is critical for SRAM layout compatibility.
- `RV770_SMC_TABLE_ADDRESS` and `RV770_SMC_SOFT_REGISTERS_START` identify fixed firmware-visible memory regions.
- Clock/value structs: `RV770_SMC_SCLK_VALUE`, `RV770_SMC_MCLK_VALUE`, `RV730_SMC_MCLK_VALUE`, `RV770_SMC_VOLTAGE_VALUE`.
- Union `RV7XX_SMC_MCLK_VALUE` allows one performance-level layout to cover RV770 and RV730 memory-clock programming variants.
- `RV770_SMC_HW_PERFORMANCE_LEVEL` and `RV770_SMC_SWSTATE` define the per-level/per-state payload sent to firmware.
- `RV770_SMC_STATETABLE` is the top-level firmware state table: thermal/system flags, SMIO voltage tables, voltage masks, and four software states (`initialState`, `ACPIState`, `driverState`, `ULVState`).
- Soft-register offsets such as `RV770_SMC_SOFT_REGISTER_seq_index` and `RV770_SMC_SOFT_REGISTER_uvd_enabled` are named offsets relative to the soft-register base.

Dependencies and integration role:
- Includes `ppsmc.h` for message/result types.
- Function declarations take `struct radeon_device *` and are implemented in `rv770_smc.c`.
- Included by `rv770_dpm.h`, so these packed structs become part of the higher-level DPM assembly path.

Risks and study notes:
- This file is ABI-sensitive: field order, packing, and fixed-width integer sizes must match firmware expectations exactly.
- `MAX_NO_VREG_STEPS` is duplicated here and in `rv770_dpm.h`; any mismatch would corrupt table interpretation.
- The anonymous union in `RV770_SMC_HW_PERFORMANCE_LEVEL` (`seqValue`/`ACIndex`) shows one byte has context-dependent meaning; study call sites to see when each interpretation applies.
