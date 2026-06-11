# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/coex.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/coex.h`
Contains Bluetooth coexistence command/notification ABI: coexistence mode/module flags, reduced-TX-power updates, channel inhibition, and old/new profile notification layouts. Important structures are `iwl_bt_coex_cmd`, `iwl_bt_coex_ci_cmd`, `iwl_bt_coex_prof_old_notif`, and `iwl_bt_coex_profile_notif`. Integration is via BT coex command groups and legacy command IDs; risk comes from versioned notification formats and dense bitfield-style policy enums that are easy to misapply.
