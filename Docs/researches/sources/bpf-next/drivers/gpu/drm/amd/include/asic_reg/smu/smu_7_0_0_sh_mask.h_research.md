# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_sh_mask.h

Source group: `group-001541-d4f352d24984`
Grouped report: `Docs/researches/groups/group-001541-d4f352d24984_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_0_sh_mask.h`
Purpose: this is a register bitfield definition header for the AMD SMU 7.0.0 block. It contains only preprocessor constants, pairing `__MASK` and `__SHIFT` macros for MMIO/indirect-register fields so driver code can pack and extract values from 32-bit registers without hardcoding bit positions.

Important symbols/configuration:
- Indirect SMU/SMC access: `GCK_SMC_IND_INDEX`, `GCK_SMC_IND_DATA`, `SMC_IND_INDEX[_0..7]`, `SMC_IND_DATA[_0..7]`, `SMC_IND_ACCESS_CNTL`.
- Clocking/PLL control: `CG_DCLK_*`, `CG_VCLK_*`, `CG_ECLK_*`, `CG_ACLK_*`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL[_2..7]`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_BYPASSCLK_SEL`.
- Messaging/mailbox interface: `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `SMC_SYSCON_*`, `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`.
- Power-management table layout: very large `DPM_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `PM_FUSES_*`, `BAPM_PARAMETERS*`, `FEATURE_STATUS`, `PM_CONFIG`, `PM_INTERVAL_CNTL_*`.
- Dynamic clock/deep sleep state control: `SMU_LCLK_DPM_STATE_*`, `SMU_LCLK_DPM_CNTL`, `SCLK_DEEP_SLEEP_CNTL*`, `LCLK_DEEP_SLEEP_CNTL*`, `TARGET_AND_CURRENT_PROFILE_INDEX*`.
- Thermal/power telemetry and throttling: `CG_THERMAL_INT_*`, `TEMPERATURE_READ_ADDR`, `CURRENT_*_TEMP`, `PACKAGE_POWER`, `PKG_PWR_*`, `TDC_*`, `PDM_*`.
- Vote/arbiter style controls: `CG_FREQ_TRAN_VOTING_[0..7]` expose per-block throttling-vote enable bits.

Dependencies:
- This header is data-only and depends on external code to provide register addresses and read/modify/write helpers.
- It is designed to be used alongside companion register-offset definitions and low-level MMIO or SMC indirect-access code.
- The numbering-heavy table macros imply consumers must already know the firmware/register layout ordering; the header itself provides no struct/type abstraction.

Integration role:
- Serves as ABI-like glue between driver code and SMU hardware/firmware register layout.
- Encodes both classic control registers and firmware-owned table/register schemas, especially DPM, fuse, thermal, and power-management data exchanged with the SMU.
- Because many entries are full-register fields (`0xffffffff`, shift `0`), this file also acts as a flattened specification of register/table slot contents, not just subfield masks.

Risks:
- No type safety: all access is macro-based, so wrong register/mask pairing will compile and silently misprogram hardware.
- Many reserved-bit definitions are present; careless writes can clobber undocumented state.
- Several naming families overlap (`GCK_SMC_*`, `SMC_IND_*`, `SMU_SMC_*`), which raises misuse risk when multiple access paths exist.
- The enormous numbered sequences (`DPM_TABLE_*`, `PM_FUSES_*`, `SMU_PM_STATUS_*`) are hard to audit manually and are prone to off-by-one or copy/paste mistakes in consumers.
- Namespace pollution is significant; including this header broadly increases macro collision risk.

Study notes:
- Treat each `<REGISTER>__<FIELD>_{MASK,SHIFT}` pair as a single logical unit.
- Prefixes are the main map: `CG_`/`GCK_` for clocking, `SMC_`/`SMU_` for firmware interface, `DPM_TABLE_` and `PM_FUSES_` for firmware data layout, `*_DEEP_SLEEP_*` and `*_DPM_*` for runtime PM state machines.
- Full-width masks with shift `0` usually mean “this register/table word is the field.”
- The file reads like generated silicon documentation exported into C macros; understanding consumers is mostly about locating which prefix family a driver path uses.
