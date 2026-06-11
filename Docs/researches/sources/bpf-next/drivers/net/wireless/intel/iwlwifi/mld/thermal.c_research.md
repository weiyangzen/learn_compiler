# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.c`
- Purpose: thermal/CT-kill and cTDP integration with firmware and optional Linux thermal framework.
- Important symbols: notification handlers `iwl_mld_handle_ct_kill_notif()` / `iwl_mld_handle_temp_notif()`, threshold programming `iwl_mld_config_temp_report_ths()`, thermal-zone callbacks, cTDP control `iwl_mld_config_ctdp()`, initialization/exit functions.
- Dependencies/integration: uses PHY thermal firmware commands/notifications, delayed work for CT-kill exit, BIOS power-limit query, and optional `CONFIG_THERMAL` registration of thermal zone and cooling device.
- Risks: large parts are `#ifdef CONFIG_THERMAL`; behavior differs significantly with/without thermal core. cTDP budget mapping is a linear scaling heuristic from platform max budget, not FW-reported capability.
- Study notes: read the non-`CONFIG_THERMAL` notification path first, then the optional kernel thermal hooks; they are layered cleanly.
