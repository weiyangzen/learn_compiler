# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0.c

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0.c`
- Purpose: common SMU14 support layer shared across SMU14 ASIC backends. It handles firmware loading, pptable sourcing, table/power context allocation, boot-value extraction from ATOM, memory/tool table address programming, feature-mask programming, gfxoff and feature control, power limit handling, interrupt registration/processing, generic DPM queries/range setting, multimedia power control, deep sleep/ULV/BACO/GPO helpers, and thermal alert enablement.
- Important symbols/config:
  - Firmware paths declared via `MODULE_FIRMWARE(...)`; microcode entry points are `smu_v14_0_init_microcode()`, `*_load_microcode()`, `*_fini_microcode()`, `*_init_pptable_microcode()`.
  - PPT sourcing split across `smu_v14_0_get_pptable_from_vbios()`, `*_get_pptable_from_firmware()`, `*_setup_pptable()`, with firmware header version dispatch to `*_set_pptable_v2_0()` / `*_v2_1()`.
  - Table lifecycle: `smu_v14_0_init_smc_tables()`, `*_fini_smc_tables()`, `*_init_power()`, `*_fini_power()`.
  - DPM control: `smu_v14_0_get_dpm_ultimate_freq()`, `*_set_soft_freq_limited_range()`, `*_set_hard_freq_limited_range()`, `*_set_single_dpm_table()`, `*_set_performance_level()`.
  - Interrupt path: `smu_v14_0_set_irq_state()`, `smu_v14_0_irq_process()`, `smu_v14_0_register_irq_handler()`, `smu_v14_0_enable_thermal_alert()`.
- Dependencies/integration:
  - Deeply integrated with firmware loaders (`amdgpu_ucode_*`), VBIOS ATOM parsers, AMDGPU IRQ infrastructure, SMU common messaging, and hardware register headers for THM/MP1 blocks.
  - Backend ppt files reuse these helpers instead of reimplementing boot-value parsing, multimedia enable/disable, BACO, power source, and generic DPM machinery.
- Risks:
  - Firmware header parsing is version-sensitive and switches on both major/minor revisions; unsupported combinations hard-fail or warn.
  - `smu_v14_0_fini_smc_tables()` frees many context pointers generically; ownership must stay aligned with what backend init functions actually allocate.
  - IRQ setup branches on `smu->is_apu` and uses different registers for APUs vs dGPUs; mismatches would break thermal/SMU-to-host interrupt handling.
  - Frequency setters encode clock IDs in message parameters and sometimes round/zero them specially; this ABI is firmware-coupled.
- Study notes:
  - This is the main shared library for SMU14; backend files mainly provide message maps, table layouts, sensor decoding, and vtable wiring.
  - The most informative flow is: firmware load -> pptable source selection -> SMU table allocation -> boot-value parsing -> backend `ppt_funcs` use of shared helpers.
