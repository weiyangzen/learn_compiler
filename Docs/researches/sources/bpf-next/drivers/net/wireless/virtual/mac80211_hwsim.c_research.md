# Research: sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.c

Source group: `group-002919-642886530bad`
Grouped report: `Docs/researches/groups/group-002919-642886530bad_research.md`

## `sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.c`
- Purpose: full software 802.11 radio simulator for `mac80211`, exposing fake radios, channels, rate tables, scanning/ROC, beaconing, MLO/NAN/PMSR, regulatory experiments, and optional userspace medium simulation through generic netlink or virtio.
- Important configuration: module params `radios`, `channels`, `paged_rx`, `rctbl`, `support_p2p_device`, `mlo`, `multi_radio`, and `regtest` drive topology and feature exposure. `enum hwsim_regtest` plus the `hwsim_world_regdom_custom_*` tables are the main regulatory-test knobs.
- Core state: `struct mac80211_hwsim_data` is the per-radio hub; it stores advertised bands/channels/rates, interface combination limits, scan/ROC work items, channel state, PS mode, stats, pending TX queue, per-link beacon timers, PMSR state, NAN state, and userspace transport metadata (`portid`, `wmediumd`, `netgroup`).
- Key helpers: per-object “magic” guards (`hwsim_*_magic`) validate `vif`, `sta`, and chanctx private memory; `get_hwsim_data_ref_from_addr()` resolves radios by MAC through a global `rhashtable`; `hwsim_get_chanwidth()` normalizes `nl80211` widths for sanity checks.
- TX/RX integration: `mac80211_hwsim_tx()` is the main driver TX hook. It selects link/channel, performs software encryption, mirrors traffic to the monitor device, and then either sends frames through userspace (`mac80211_hwsim_tx_frame_nl()` via netlink/virtio) or delivers them directly to peer radios (`mac80211_hwsim_tx_frame_no_nl()`). RX is fed back into mac80211 by `mac80211_hwsim_rx()`.
- Control-plane integration: the file registers a generic-netlink family `MAC80211_HWSIM`, a per-net namespace state block (`struct hwsim_net`), a platform driver, debugfs knobs, a global monitor netdev, and optionally a virtio transport. Radio create/delete/get operations are exposed to userspace and multicast config changes.
- Feature exposure: three `ieee80211_ops` tables split behavior for simple radios, chanctx/multi-channel radios, and MLO radios. Capability tables advertise HT/VHT/HE/EHT/UHR/S1G support across 2/5/6 GHz, plus NAN, PMSR, background radar, and multi-radio decomposition.
- Risks visible in this excerpt:
  - `hwsim_world_regdom_custom_04` sets `.n_reg_rules = 6` but lists 7 `REG_RULE()` entries, which looks like a declarative mismatch.
  - `mac80211_hwsim_tx_frame_nl()` serializes retry data from `info->status.rates[]` instead of the prepared control rates, which is suspicious for pre-TX reporting.
  - `mac80211_hwsim_send_pmsr_ftm_request_peer()` emits `NL80211_PMSR_FTM_REQ_ATTR_BURST_DURATION` twice.
  - The TODO at file top is real technical debt: RX filter handling is incomplete, and TSF/IBSS airtime simulation is intentionally inaccurate.
- Study notes: follow the lifecycle from `init_mac80211_hwsim()` to `mac80211_hwsim_new_radio()`, then trace one TX through `mac80211_hwsim_tx()` and one userspace round-trip through `HWSIM_CMD_FRAME`/`HWSIM_CMD_TX_INFO_FRAME`. That covers most of the module’s architecture.
