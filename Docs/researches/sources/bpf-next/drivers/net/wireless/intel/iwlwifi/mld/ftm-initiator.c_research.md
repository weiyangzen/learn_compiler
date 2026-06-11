# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.c`
Implements PMSR/FTM initiator support: request translation into `TOF_RANGE_REQ_CMD`, per-peer target/channel/flag setup, notification parsing, cfg80211 result reporting, and restart cleanup. Key entry points are `iwl_mld_ftm_start()`, `iwl_mld_handle_ftm_resp_notif()`, and `iwl_mld_ftm_restart_cleanup()`, with policy defaults drawn from `constants.h`.

It integrates cfg80211 FTM requests with firmware location APIs and MLD association/link state. Risks/study notes: only one request is serialized at a time, several features remain `TODO` or approximate (secured ranging, AP timestamp conversion, hardcoded beacon interval, no explicit unprotected debugfs support), and channel-width/format mapping is strict and rejects unsupported configs.
