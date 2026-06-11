# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/iface.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/iface.c`
Implements MAC-context/VIF lifecycle and selected interface-scoped notifications: add/remove/cleanup of `iwl_mld_vif`, translation of mac80211 iftypes into firmware `MAC_CONFIG_CMD`, association follow-up, probe-response NoA/CSA caching, UAPSD misbehaving-AP logging, and the 2.4 GHz 40 MHz CCA workaround. Important routines are `iwl_mld_mac_fw_action()`, `iwl_mld_add_vif()`, `iwl_mld_rm_vif()`, `iwl_mld_set_wifi_gen()`, and notification handlers that map FW IDs back to `ieee80211_vif`. Risks are heavy dependence on valid `fw_id`/link mappings, direct mutation of advertised HT/HE capabilities during the CCA workaround, and MLO caveats called out in comments where flows still assume a single link.
