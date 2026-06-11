# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0.c

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0.c`
- Purpose: shared SMU15 support layer used by multiple SMU15-family backends. It handles firmware/PPT loading, generic table allocation, boot-value extraction, message-based frequency/power control, IRQ registration, BACO, and common reset/event flows.
- Important symbols/config:
  - Firmware/PPT path: `smu_v15_0_init_microcode()`, `smu_v15_0_load_microcode()`, `smu_v15_0_init_pptable_microcode()`, `smu_v15_0_setup_pptable()`, `smu_v15_0_get_pptable_from_firmware()/vbios()`.
  - Common state alloc/free: `smu_v15_0_init_smc_tables()/fini_smc_tables()`, `smu_v15_0_init_power()/fini_power()`.
  - Runtime helpers: `smu_v15_0_get_dpm_ultimate_freq()`, `smu_v15_0_set_soft_freq_limited_range()`, `smu_v15_0_set_performance_level()`, `smu_v15_0_set_power_limit()`.
  - Interrupt/BACO/reset helpers: `smu_v15_0_register_irq_handler()`, `smu_v15_0_wait_for_event()`, `smu_v15_0_baco_*()`.
- Dependencies:
  - AMDGPU firmware loader, ATOM tables, SOC15 register access, IRQ infrastructure, and `smu_cmn_*` message helpers.
  - ABI knowledge of SMU firmware header versions 2.0/2.1 and multiple ATOM firmware/smu_info revisions.
- Integration role:
  - Serves as the reusable “base class” for SMU15 backends; chip-specific files delegate to these helpers for common mechanics.
  - Bridges VBIOS/firmware metadata into `smu_table.boot_values` and generic AMDGPU power-management state.
- Risks:
  - `smu_v15_0_load_microcode()` only assigns `mp1_fw_flags` inside the `smu->is_apu` branch but tests it unconditionally afterward; on non-APU paths this is fragile.
  - `smu_v15_0_fini_smc_tables()` frees `user_overdrive_table` nowhere in this visible code even though init allocates it.
  - `smu_v15_0_set_irq_state()` has a misspelled parameter name `tyep`; harmless but signals low polish in this path.
- Study notes:
  - This file is the shared control plane; chip files mainly provide message maps, table layouts, and policy decisions on top of it.
  - The boot-value parsing switch is a useful reference for ATOM revision handling.
