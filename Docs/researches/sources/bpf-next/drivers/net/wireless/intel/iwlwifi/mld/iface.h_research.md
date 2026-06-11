# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/iface.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/iface.h`
Declares the per-VIF state model used across the driver. `struct iwl_mld_vif` separates restart-cleared fields from restart-persistent ones, embeds default and per-link state, EMLSR state/work items, ROC auxiliary STA, and low-latency/power/debugfs fields; enums `iwl_mld_emlsr_blocked`, `iwl_mld_emlsr_exit`, and `iwl_mld_cca_40mhz_wa_status` define policy state machines shared with other modules. The helper macros/functions (`for_each_mld_vif_valid_link`, dereference helpers, `iwl_mld_vif_low_latency()`) are structural dependencies for interface, link, low-latency, and recovery code, so layout/semantic changes ripple widely.
