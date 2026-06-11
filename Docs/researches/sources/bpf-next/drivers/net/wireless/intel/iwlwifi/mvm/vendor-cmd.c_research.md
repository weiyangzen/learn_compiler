# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/vendor-cmd.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/vendor-cmd.c`

- Purpose: registers Intel vendor nl80211 commands/events for MVM and implements a small vendor control surface around CSME connectivity and ownership, plus a roaming-forbidden event.
- Important symbols: `iwl_mvm_vendor_attr_policy` defines accepted netlink attribute types; `iwl_mvm_vendor_get_csme_conn_info()` returns auth mode/SSID/cipher/channel/BSSID; `iwl_mvm_vendor_host_get_ownership()` forwards host ownership requests to MEI/CSME; `iwl_mvm_vendor_cmds_register()` publishes the command/event tables; `iwl_mvm_send_roaming_forbidden_event()` emits asynchronous vendor events.
- Configuration and dependencies: depends on cfg80211 vendor command/event APIs, Intel vendor attribute/command IDs from `nl80211-vnd-intel.h`, and MVM MEI/CSME helpers protected by `mvm->mutex`.
- Integration role: this is the userspace-facing extension point for Intel-specific management features that are not part of generic cfg80211/mac80211 APIs.
- Risks: the implemented commands ignore inbound payload content and only use the call context, so the attribute policy is mostly registration metadata here. Reply/event buffer sizes are fixed at 200 bytes. `iwl_mvm_send_roaming_forbidden_event()` assumes a valid `vif` very early.
- Study notes: useful when mapping private netlink ABI. The command table and event table are the authoritative visible interface in this subset.
