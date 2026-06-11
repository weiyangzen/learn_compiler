# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c`
- Purpose: SMU7/Polaris/VegaM power-tuning control for DIDT, CAC, package power limit, and user TDP adjustment.
- Important symbols/config: large static `gpu_pt_config_reg` tables (`GCCACConfig_*`, `DIDTConfig_*`) encode per-ASIC register programming with `0xFFFFFFFF` sentinels; `DIDTBlock_Info` and `Polaris11_DIDTBlock_Info` build the SMC block-function bitfield.
- Key logic: `smu7_program_pt_config_registers()` is the generic register writer for direct, SMC-indirect, DIDT-indirect, and GC_CAC-indirect spaces; `smu7_enable_didt_config()` enters RLC safe mode, broadcasts per shader engine via `GRBM_GFX_INDEX`, programs tables by `chip_id`, then enables DIDT and Polaris11-specific DPM/MC-blackout workarounds.
- Dependencies/integration: tightly coupled to `pp_hwmgr`, `smu7_hwmgr`, CGS register IO, SMC messaging (`smum_send_msg_to_smc*`), AtomBIOS efuse reads, and platform capability bits like `PHM_PlatformCaps_*`.
- Risks/study notes: behavior is dominated by hard-coded register tables and ASIC/revision/vendor branches; the enable/disable flow is asymmetric (`smu7_enable_didt()` only sends `PPSMC_MSG_Didt_Block_Function` on enable); power-limit/TDP values are scaled (`n << 8`, `usTDP * 256`), so unit tracking matters.
