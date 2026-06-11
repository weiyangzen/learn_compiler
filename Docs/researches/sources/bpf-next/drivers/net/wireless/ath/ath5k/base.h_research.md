# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/base.h

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/base.h`
- Purpose: small shared header for base-layer data structures and public entry points.
- Important symbols: `struct ath5k_buf` wraps a DMA descriptor, skb, DMA addresses, and cached retry table; `struct ath5k_vif` stores per-interface association/opmode/beacon buffer state; `struct ath5k_vif_iter_data` is the accumulator used while scanning active interfaces. It also declares the main runtime APIs such as `ath5k_start`, `ath5k_stop`, `ath5k_tx_queue`, `ath5k_beacon_config`, `ath5k_init_ah`, and `ath5k_deinit_ah`.
- Dependencies: forward-declares mac80211, cfg80211, and ath5k types so `base.c`/`debug.c` can share structures without pulling full headers everywhere.
- Integration role: exposes the “driver core” surface used across this ath5k subset, especially vif/beacon/queue management and init/deinit entry points.
- Risks: both helper macros are suspiciously written against `ah` instead of the macro parameter (`ath5k_hw_hasbssidmask(_ah)` and `ath5k_hw_hasveol(_ah)`), creating an implicit dependency on a local variable named `ah` and making the macros unsafe outside that pattern.
- Study notes: this file is useful as an index of the runtime entry points and per-buffer/per-vif state that `base.c` manipulates.
