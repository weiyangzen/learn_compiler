# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_d.h

Source group: `group-001546-1f8d93fef280`
Grouped report: `Docs/researches/groups/group-001546-1f8d93fef280_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_d.h`
- Purpose: pure register-address map for AMD SMU 7.1.3 era hardware. It exposes numeric constants only, with no logic, and is effectively part of the driver-to-hardware ABI.
- Important symbols/configuration: the file is organized by register families such as `mmSMC_*` message/response and indirect-access ports, `ixSMC_*` system-control registers, clock/power/thermal blocks like `ixCG_*`, `ixTHM_*`, `ixPWR_*`, ROM access via `ixROM_*`, and very large table-like regions such as `ixMCARB_DRAM_TIMING_TABLE_*`, `ixDPM_TABLE_*`, `ixSOFT_REGISTERS_TABLE_*`, and `ixSMU_PM_STATUS_*`.
- Dependencies: downstream driver code must combine these constants with MMIO or indexed-register access helpers. The naming split between `mm*` and `ix*` indicates different access paths/register spaces, and many aliases exist for per-instance blocks such as `GCK0..3`, `SMC0..3`, `SMU0..3`, and `ROM0..3`.
- Integration role: this header is the numeric backbone for SMU messaging, firmware status reads, clock/thermal/power management programming, ROM reads, and telemetry/status scraping. Any code touching SMU firmware or power management on this ASIC generation likely depends on these exact values.
- Risks: correctness is entirely in the numeric values, so even a one-bit typo is a hardware protocol bug. The file contains many aliases and irregularities that are easy to misuse, including overlapping address aliases, non-monotonic numbering like `mmSMC_MSG_ARG_11`, mixed formatting/casing, and suspicious sequence breaks such as `ixSOFT_REGISTERS_TABLE_28` being out of line with neighboring entries.
- Study notes: treat this as generated/vendor-authored data, not hand-maintained business logic. For understanding runtime behavior, focus first on the high-value clusters: SMC mailbox registers, indirect index/data pairs, DPM/soft-register tables, PM status banks, and thermal/power-control blocks.
