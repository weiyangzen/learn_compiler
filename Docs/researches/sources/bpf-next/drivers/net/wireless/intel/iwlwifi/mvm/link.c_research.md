# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/link.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/link.c`
- Purpose: manages per-link firmware link contexts for multi-link capable firmware/mac80211 state, including add/modify/remove/disable flows and default link initialization.
- Important symbols:
  - `iwl_mvm_add_link()`, `iwl_mvm_link_changed()`, `iwl_mvm_remove_link()`, `iwl_mvm_disable_link()`.
  - `iwl_mvm_set_link_fw_id()` assigns a default firmware link ID from the MAC ID when unset.
  - `iwl_mvm_link_cmd_send()` is the common `LINK_CONFIG_CMD` sender.
  - `iwl_mvm_init_link()` seeds per-link state such as invalid sta IDs and SMPS requests.
- Configuration and behavior:
  - Command content depends on `LINK_CONFIG_CMD` version (`listen_lmac` omitted from v2+, `flags_mask` omitted from v6+).
  - `iwl_mvm_link_changed()` encodes QoS/basic rates/protection flags/HE/EHT options, BSS color, RU 2 MHz block, nontransmitted BSSID data, CSA TX blocking, and active/inactive transitions.
  - HE/EHT enablement is filtered by module params (`disable_11ax`, `disable_11be`), association state, and PHY-context command version.
- Dependencies: mac80211 `ieee80211_bss_conf`, per-link `iwl_mvm_vif_link_info`, PHY contexts, session protection, SF update, rate/protection/QoS helper functions from MAC-context code, and firmware command/version helpers.
- Integration role: this is the per-link analogue to MAC context management; it translates link-local mac80211 state into `LINK_CONFIG_CMD` for firmware with MLO-era APIs.
- Risks:
  - Driver assumes `link ID == MAC ID` in nearby code paths elsewhere; here `fw_link_id` indirection exists, so mismatches would be subtle.
  - `iwl_mvm_link_changed()` contains many state-dependent branches; invalid `link_info->phy_ctxt` during active transitions is silently tolerated in some cases and fatal in others.
  - Commented assumptions like default beacon interval knowledge or EHT puncturing conditions indicate incomplete FW/driver contract coverage.
- Study notes: compare this file with `mac-ctxt.c`: `mac-ctxt.c` owns whole-interface contexts, while `link.c` handles per-link refinement for newer firmware APIs.
