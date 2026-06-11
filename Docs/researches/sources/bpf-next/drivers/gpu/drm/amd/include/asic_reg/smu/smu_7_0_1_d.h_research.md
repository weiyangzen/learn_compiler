# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_d.h

Source group: `group-001542-114c1119355c`
Grouped report: `Docs/researches/groups/group-001542-114c1119355c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_d.h`

Purpose: auto-generated-style register definition header for AMD SMU/SMC 7.0.1 hardware. It contributes no executable logic; it is a flat ABI map from symbolic register names to MMIO/indirect register addresses used by DRM/AMDGPU low-level code.

Important symbols/configuration: the file is dominated by `#define` constants in a few clear families. `mm*` names such as `mmSMC_IND_INDEX`, `mmSMC_MESSAGE_0`, `mmGPIOPAD_*`, `mmROM_*` look like direct MMIO offsets. `ix*` names such as `ixCG_DCLK_CNTL`, `ixSMU_STATUS`, `ixSMU_PM_STATUS_*`, `ixROM_CNTL` look like indexed/indirect register addresses. Several aliases map the same offset under different block names (`mmGCK_*`, `mmSMC_*`, `mmSMU_*`, `mmROM_*` all reuse `0x80`-`0x87` style index/data ports), which suggests multiple front-door naming conventions for the same access mechanism. Large contiguous tables define firmware-visible SRAM/register windows: `ixDPM_TABLE_1` through `ixDPM_TABLE_510`, `ixMCARB_DRAM_TIMING_TABLE_*`, `ixMC_REGISTERS_TABLE_*`, `ixFAN_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, `ixPM_FUSES_*`, and `ixSMU_PM_STATUS_*`.

Dependencies: this header depends only on the C preprocessor and inclusion by driver code that knows how to perform MMIO or indexed register access. There are no structs, enums, helpers, or bitfield masks here, so consumers must pair these address constants with separate accessors and, likely, separate bitfield definition headers.

Integration role: it is a hardware contract layer between the AMDGPU SMU/thermal/power-management code and a specific ASIC generation. The named blocks show the integration surface: clocking (`ixCG_*`, `ixSPLL_*`, `ixMPLL_*`), power management (`ixGENERAL_PWRMGT`, `ixSCLK_PWRMGT_CNTL`, `ixCURRENT_PG_STATUS`), firmware messaging (`mmSMC_MESSAGE_*`, `mmSMC_RESP_*`, `mmSMC_MSG_ARG_*`, `ixSMU_INPUT_DATA`), thermal/fan control (`ixCG_THERMAL_*`, `ixCG_FDO_CTRL*`, `ixCG_TACH_*`, `ixTHM_TMON*`), ROM access (`ixROM_*`), and firmware tables/status windows (`ixDPM_TABLE_*`, `ixSMU_PM_STATUS_*`).

Risks: this file is highly sensitive to ASIC-version mismatches because every constant is a hardcoded address. Alias duplication increases the chance of using the right numeric offset through the wrong semantic name. The massive sequential tables are error-prone for manual maintenance and hard to audit visually; any off-by-one or copy/paste drift would silently corrupt firmware communication. Also, the lack of bit definitions means callers can easily misuse registers unless paired with the correct companion headers.

Study notes: treat this as a register atlas, not behavior. Start by grouping names by subsystem rather than reading linearly. The most operationally important clusters visible here are SMC/SMU message ports, DPM table windows, thermal/fan registers, ROM programming registers, and PM status arrays. When tracing runtime behavior elsewhere in the driver, look for reads/writes against these symbols to reconstruct command flow and firmware data layout.
