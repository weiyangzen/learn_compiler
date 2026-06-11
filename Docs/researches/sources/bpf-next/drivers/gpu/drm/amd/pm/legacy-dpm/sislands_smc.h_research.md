# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/sislands_smc.h

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/sislands_smc.h`
- Purpose: packed ABI definition for SI/Sea Islands SMC firmware tables, status blocks, and soft-register offsets.
- Important symbols/configuration: `#pragma pack(push, 1)` makes layout exact. Key packed types include `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_STATETABLE`, `PP_SIslands_CacConfig`, `SMC_SIslands_MCRegisters`, `SMC_SISLANDS_SPLL_DIV_TABLE`, and `Smc_SIslands_DTE_Configuration`. Soft-register offsets such as `SI_SMC_SOFT_REGISTER_*` define the SRAM mailbox layout.
- Dependencies: includes `ppsmc.h` and declares exported SI SMC helper prototypes implemented in `si_smc.c`.
- Integration role: driver code fills these exact binary structures and copies them into SMC SRAM; the firmware interprets them directly, so this header is effectively an on-device ABI contract.
- Risks: any field reorder, packing change, or type-width mismatch would corrupt firmware communication. Flexible array/member layout in `SISLANDS_SMC_SWSTATE` and the embedded `driverState` plus `dpmLevels[]` table need careful size reasoning.
- Study notes: compare this with `si_dpm.h`: this file is firmware-facing, while `si_dpm.h` is richer host-side metadata. The firmware header offset macros near the end show how the driver locates tables inside SMC firmware images.
