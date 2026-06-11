# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw.c`
- Purpose: major firmware bring-up/orchestration file for MVM: start/init/runtime ucode loading, ALIVE notification handling, RF-kill-safe init, PHY/NVM setup, regulatory/BIOS-derived tables, SAR/PPAG/TAS/LARI/UATS config, and recovery plumbing.
- Important symbols:
  - Boot path: `iwl_mvm_load_ucode_wait_alive()`, `iwl_run_unified_mvm_ucode()`, `iwl_run_init_mvm_ucode()`, `iwl_mvm_load_rt_fw()`, `iwl_mvm_up()`, `iwl_mvm_load_d3_fw()`.
  - Notification handlers: `iwl_alive_fn()`, `iwl_wait_init_complete()`, `iwl_wait_phy_db_entry()`, `iwl_mvm_mfu_assert_dump_notif()`, `iwl_mvm_rx_mfuart_notif()`.
  - Command send helpers: `iwl_send_tx_ant_cfg()`, `iwl_send_rss_cfg_cmd()`, `iwl_send_phy_cfg_cmd()`, `iwl_mvm_send_dqa_cmd()`, `iwl_mvm_send_recovery_cmd()`.
  - Platform-policy init: `iwl_mvm_lari_cfg()`, `iwl_mvm_ppag_init()`, `iwl_mvm_sar_init()`, `iwl_mvm_sar_geo_init()`, `iwl_mvm_tas_init()`, `iwl_mvm_uats_init()`, `iwl_mvm_sgom_init()`.
- Configuration/features are highly firmware- and platform-gated: command versions, API/capability bits, device family checks, BIOS/ACPI/UEFI tables, RF kill state, unified-vs-init firmware model, DQA/new-RX/new-station APIs, and thermal/RFI/PTP/time-sync hooks.
- Dependencies: nearly every core subsystem is touched here: transport, firmware runtime, NVM/PNVM, ACPI/BIOS regulatory tables, paging, PHY DB, scanning, LED sync, SAR/PPAG/TAS policy helpers, MEI, debug TLVs, mac80211/cfg80211.
- Integration role: this is the central “firmware control plane” for MVM. `iwl_mvm_up()` sequences hardware start, firmware boot, queue/config initialization, regulatory power policy, scan configuration, recovery state restore, and optional telemetry hooks.
- Risks:
  - Extensive version/capability branching means platform regressions often come from missed combinations rather than single-path bugs.
  - Error handling is mostly linear but spans many side effects; partial init followed by `iwl_mvm_stop_device()` is the main rollback boundary.
  - Several helpers intentionally treat unsupported/missing BIOS tables as non-fatal, so behavior differences may be silent rather than explicit.
  - `iwl_alive_fn()` and bring-up code interpret multiple notification structure versions; malformed or unexpected packet sizes drop progress.
- Study notes: start with `iwl_mvm_up()` as the top-level runtime path, then drill into `iwl_mvm_load_rt_fw()` and `iwl_mvm_load_ucode_wait_alive()`. Separate “firmware boot sequencing” from “policy table uploads” to keep the file tractable.
