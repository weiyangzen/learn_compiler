# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/fw.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/fw.c`
Owns firmware bring-up, shutdown, and post-alive configuration for the MLD opmode: it starts HW, waits for `UCODE_ALIVE_NTFY`, loads PNVM, sends init/PHY config, then applies runtime config such as antenna, RSS, scan, power, LED, SAR/PPAG/SGOM/TAS, and MCC. Key symbols are `iwl_mld_load_fw_wait_alive()`, `iwl_mld_run_fw_init_sequence()`, `iwl_mld_config_fw()`, `iwl_mld_start_fw()`, and `iwl_mld_send_recovery_cmd()`; dependencies include transport start/stop, notification-wait infra, PHY/power/coex/thermal/regulatory helpers, and firmware debug/error-log plumbing. Main risks are strict notification version/size coupling in `iwl_alive_fn()`, restart-only branches (`in_hw_restart`, recovery DB upload) that change boot sequencing, and many early-return failure points where integration correctness depends on `iwl_mld_stop_fw()` cleaning partial state.
