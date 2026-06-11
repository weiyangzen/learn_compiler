# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/smu_v11_0.c

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/smu_v11_0.c`
- Purpose: common SMU11 support layer for AMDGPU power management. It handles SMU firmware load/check, powerplay table setup, table allocation/teardown, boot clock discovery from ATOM BIOS, SMC message plumbing, interrupt handling, BACO/reset flows, DPM range control, fan control, PCIe link queries, and feature toggles used by ASIC-specific `ppt_funcs`.
- Important symbols: `smu_v11_0_init_microcode`, `smu_v11_0_load_microcode`, `smu_v11_0_setup_pptable`, `smu_v11_0_init_smc_tables`, `smu_v11_0_get_vbios_bootup_values`, `smu_v11_0_set_soft_freq_limited_range`, `smu_v11_0_set_hard_freq_limited_range`, `smu_v11_0_set_performance_level`, `smu_v11_0_baco_set_state`, `smu_v11_0_irq_process`, `smu_v11_0_init_msg_ctl`. Firmware blobs are declared with `MODULE_FIRMWARE(...)`.
- Configuration and hardware coupling: hardcoded register offsets and masks for THM/MP/SMUIO/PCIe; many `amdgpu_ip_version()` branches gate behavior for specific chips; BACO, GFXOFF, fan, display count, and power-limit code all depend on feature bits and firmware message availability.
- Dependencies: core AMDGPU/SMU headers (`amdgpu.h`, `amdgpu_smu.h`, `smu_cmn.h`), ATOM BIOS helpers, SOC15 register macros, firmware header structs, IRQ framework, reboot/poweroff helpers.
- Integration role: provides reusable backend operations that ASIC-specific files like Vangogh or later SMU families can reuse via `ppt_funcs`; it is the bridge between generic SMU abstractions and low-level register/SMC transactions.
- Risks: many paths trust firmware/table layout versions and message support; unit conversions vary (`10 KHz`, `MHz`, PWM scale, milliwatts/watts); some functions ignore return values from ATOM clock queries; state is spread across `smu_table`, `smu_dpm`, `smu_power`, and `user_dpm_profile`, so partial init/failure paths matter.
- Study notes: good entry points are `smu_v11_0_get_vbios_bootup_values` for BIOS-derived state, `smu_v11_0_set_performance_level` for policy-to-clock mapping, and `smu_v11_0_irq_process` for runtime events. The file effectively defines the SMU11 contract consumed by per-ASIC policy modules.
