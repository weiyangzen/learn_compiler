# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_main.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_main.h`
- Purpose: primary internal type/state header for the RSI driver.
- Important symbols/config: debug zones, FSM enum `RSI_FSM_STATES`, queue constants, WoWLAN flags, `struct skb_info`, `struct vif_priv`, `struct cqm_info`, `struct rsi_rate_config`, the main state objects `struct rsi_common` and `struct rsi_hw`, and `struct rsi_host_intf_ops`.
- Integration role: defines almost all shared mutable state spanning firmware init, queues, MAC state, scan/ROC, PS, keys, stations, transport hooks, and debugfs.
- Dependencies: mac80211/cfg80211 core structs, `rsi_ps.h`, and bus-specific `rsi_dev` private structs referenced as opaque pointers.
- Risks: `struct rsi_common` is very large and cross-cutting; many files mutate the same flags under different locks, so understanding lock discipline is essential. Host-interface ops are partly optional (`reinit_device`, `ta_reset`), so call sites must respect transport capabilities.
- Study notes: this header is the map of the subsystem. Read it early, then revisit once the init FSM and mac80211 ops make sense.
