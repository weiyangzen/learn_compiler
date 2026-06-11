# Research: sources/bpf-next/drivers/gpu/drm/radeon/sumo_smc.c

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_smc.c`
- Purpose: Sumo-side SMU/RCU helper layer for service-message dispatch, M3 arbiter programming, alt-VDDNB notifications, boost timer setup, TDP limit programming, and firmware-version reads.
- Important symbols: `sumo_send_msg_to_smu`, `sumo_initialize_m3_arb`, `sumo_smu_notify_alt_vddnb_change`, `sumo_enable_boost_timer`, `sumo_set_tdp_limit`, `sumo_boost_state_enable`, `sumo_get_running_fw_version`; service IDs `SUMO_SMU_SERVICE_ROUTINE_*`.
- Dependencies: MMIO/RCU access macros from Radeon core and register definitions from `sumod.h`; runtime policy comes from `sumo_power_info`.
- Integration role: narrow bridge from DPM policy to firmware-controlled behavior. `sumo_dpm.c` uses this for boost, power-gating init, alternate NB voltage behavior, and firmware introspection.
- Risks: polling loops do not report timeout/failure, so hangs degrade into silent misprogramming; `sumo_set_tdp_limit` only maps indices `0,1,2,3,4,7`, and the default path leaves `regoffset` at zero, which is dangerous if an unexpected index reaches it.
- Study notes: this file is intentionally small; most complexity is in register/message sequencing rather than algorithms.
