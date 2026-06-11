# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_d.h

Source group: `group-001543-c95d03c24aa7`
Grouped report: `Docs/researches/groups/group-001543-c95d03c24aa7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_d.h`

- Purpose: flat register-address map for AMD SMU 7.1.0 era hardware. It is a pure definition header: no logic, only `#define` constants naming MMIO and indirect-register offsets.
- Important symbols/configuration: naming splits into `mm*` and `ix*` families. `mm*` entries are low register indices or message ports (`mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`, `mmSMC_IND_*`); `ix*` entries are larger indirect addresses for clocking, PLL, thermal, ROM, power, fuse, and status blocks.
- Notable register groups visible here:
  - Indirect SMU/SMC/GCK/ROM access ports: repeated aliases like `mmSMC_IND_INDEX`, `mmSMU_SMC_IND_INDEX`, `mmROM_SMC_IND_INDEX`.
  - Firmware/message interface: `mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`, `ixSMU_STATUS`, `ixSMU_FIRMWARE`, `ixSMU_INPUT_DATA`.
  - Power-management tables/status: very large contiguous `ixDPM_TABLE_*`, `ixPM_FUSES_*`, `ixSMU_PM_STATUS_*`, plus feature/temperature/TDC registers.
  - Thermal/fan control: `ixCG_THERMAL_*`, `ixCG_FDO_CTRL*`, `ixCG_TACH_*`, `ixTHM_TMON*`.
  - ROM and GPIO access: `ixROM_*`, `mmGPIOPAD_*`.
- Dependencies/integration role: this header is hardware ABI glue for low-level GPU driver code. Other source must pair these numeric addresses with MMIO helpers, indirect-index/data protocols, and firmware message sequencing. The contiguous table ranges suggest firmware table dumping/parsing code can iterate numerically instead of naming each register.
- Risks:
  - Many aliases share identical numeric offsets under different block namespaces; using the wrong semantic name can obscure which engine/path is being accessed.
  - The file is enormous and untyped, so copy/paste mistakes or off-by-one use of adjacent table entries are easy and compile cleanly.
  - These constants encode silicon/firmware contracts; changing values or assuming arithmetic relationships outside the visible contiguous ranges would be dangerous.
- Study notes: treat it as generated register metadata. For understanding runtime behavior, focus first on the small control interfaces (`IND_INDEX/DATA`, `MESSAGE/RESP/ARG`, thermal/fan blocks) before the bulk tables (`DPM_TABLE_*`, `MCARB_*`, `MC_REGISTERS_*`, `SMU_PM_STATUS_*`).
