# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.c`
- Purpose: builds and sends transmit link configuration (rate/capability) commands to firmware, handles TLC update notifications, and derives AMSDU limits per TID.
- Important symbols: capability translators `iwl_mld_get_tlc_cmd_flags()`, `iwl_mld_fill_{vht,he,eht}_rates()`, version converters `...to_v5()` / `...to_v4()`, sender `iwl_mld_send_tlc_cmd()`, public `iwl_mld_config_tlc_{link,phy}()`, and notification handler `iwl_mld_handle_tlc_notif()`.
- Dependencies/integration: uses STA/link state, local interface HE/EHT/UHR caps, PHY mapping, firmware TLC command versions 4/5/6, and updates mac80211 aggregate limits from firmware AMSDU decisions.
- Risks: standards-heavy capability merging across HT/VHT/HE/EHT/UHR, plus command-version downgrades that transform struct layout and `sta_mask` semantics; AMSDU sizing depends on TX FIFO size and link/LMAC topology.
- Study notes: understand TLC in two halves: outbound capability/rate packing on association/phy updates, and inbound FW-selected rate/AMSDU updates adjusting mac80211 aggregates.
