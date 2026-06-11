# Research: sources/bpf-next/drivers/gpu/drm/radeon/sislands_smc.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sislands_smc.h`
- Purpose: packed firmware-facing ABI for SI Islands SMC state tables, fan/CAC/MC timing data, plus host-side SMC access function prototypes.
- Important symbols: `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_STATETABLE`, `PP_SIslands_FanTable`, `PP_SIslands_CacConfig`, `SMC_SIslands_MCRegisters`, `SMC_SISLANDS_SPLL_DIV_TABLE`; firmware header offsets such as `SISLANDS_SMC_FIRMWARE_HEADER_stateTable`.
- Dependencies: includes `ppsmc.h`; function prototypes depend on `struct radeon_device`, `PPSMC_Result`, and `PPSMC_Msg`.
- Integration role: defines the exact binary layout copied into SMC SRAM/firmware tables and the control surface for starting, stopping, loading, and messaging the SMC.
- Risks: `#pragma pack(push, 1)` means layout drift is fatal; flexible-array `SISLANDS_SMC_SWSTATE.levels[]` requires careful allocation/sizing; all offsets are firmware ABI, so host/firmware version mismatch is a major hazard.
- Study notes: map fields back to `sid.h` register names: many `vCG_*`, `vMPLL_*`, voltage, watermark, and throttle fields are precomputed register images rather than abstract policy values.
