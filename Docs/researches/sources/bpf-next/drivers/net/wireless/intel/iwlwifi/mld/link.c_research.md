# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/link.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/link.c`
Owns link-context programming and several link-quality/notification helpers. The first half manages `LINK_CONFIG_CMD` add/modify/remove, fills rate/protection/QoS/HE fields, activates/deactivates links, and maintains per-link probe-response/CSA state; the second half handles missed-beacon logic, beacon-filter notifications, and computes a link “grade” from RSSI, channel load, and puncturing/subchannel width. Important dependencies are `ieee80211_bss_conf`, channel contexts/PHY objects, EMLSR helpers, TLC, session protection, and firmware ID mappings; main risks are many implicit invariants (`chan_ctx` present for active links, writable HE caps, sorted RSSI map, fixed-point scaling) and tricky EMLSR exit logic driven by beacon-loss thresholds.
