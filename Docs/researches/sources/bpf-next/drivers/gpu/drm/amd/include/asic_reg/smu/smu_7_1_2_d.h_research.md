# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h

Source group: `group-001545-61e853392d1b`
Grouped report: `Docs/researches/groups/group-001545-61e853392d1b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h`

- Purpose: pure register-definition header for AMD SMU 7.1.2. It exposes numeric MMIO/indirect-register addresses as preprocessor macros; there is no executable logic, typing, or validation here.
- Important symbols/configuration:
  - `mm*` macros are low register offsets for indexed or direct access paths, especially SMC/SMU/GCK/ROM indirect windows such as `mmSMC_IND_INDEX`, `mmSMC_IND_DATA`, `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`.
  - `ix*` macros are large indirect register addresses for clocking, PLL, thermal, power-management, ROM, and SMU tables, e.g. `ixCG_*`, `ixSMU_*`, `ixGENERAL_PWRMGT`, `ixROM_*`.
  - Large contiguous table regions are flattened into individual names: `ixDPM_TABLE_1..490`, `ixMCARB_DRAM_TIMING_TABLE_*`, `ixMC_REGISTERS_TABLE_*`, `ixFAN_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, `ixSMU_PM_STATUS_*`.
  - Several alias families map the same numeric address into different functional namespaces, e.g. `mmGCK_*`, `mmSMC_*`, `mmSMU_*`, `mmROM_*`.
- Dependencies: consumers need MMIO/register-access helpers elsewhere in the driver; this file only provides constants. It likely pairs with separate bitfield/mask headers, but none are visible here.
- Integration role: this is part of the hardware ABI surface. Any SMU firmware messaging, clock/power programming, thermal management, ROM access, or DPM table inspection in the driver will depend on these exact numeric definitions.
- Risks:
  - Hard-coded, manually expanded tables are error-prone and difficult to audit.
  - Address aliasing is intentional in places but easy to misuse; for example different subsystem prefixes share offsets.
  - Naming consistency is imperfect (`mmSMC_IND_INDEX_11`/`DATA_11` use unusual numbering and overlap numerically with `mmSMU_IND_INDEX_3`/`DATA_3`), so readers should not assume a single clean numbering scheme.
  - No type safety: any wrong macro use still compiles and can target the wrong hardware register.
- Study notes: read this as a memory map, not as logic. The useful mental buckets are SMC message transport, SMU status/data tables, clock/PLL control, thermal/fan control, power-management control, and ROM/firmware access.
