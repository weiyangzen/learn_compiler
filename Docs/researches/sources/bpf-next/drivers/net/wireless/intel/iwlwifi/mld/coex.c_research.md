# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.c`
Small Bluetooth coexistence module: `iwl_mld_send_bt_init_conf()` pushes initial BT coexistence config, and `iwl_mld_handle_bt_coex_notif()` toggles `mld->bt_is_active` based on whether the firmware notification payload is all-zero. It depends on FW coex API headers, host-command transport, and `iwl_mld_emlsr_check_bt()` from MLO code.

Its integration role is state propagation from BT coexistence firmware notifications into higher-level MLO/EMLSR policy. Study note: the “all-zero means BT off” contract is very compact but brittle if the notification layout ever changes.
