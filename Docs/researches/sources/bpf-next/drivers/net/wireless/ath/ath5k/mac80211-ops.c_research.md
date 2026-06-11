# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/mac80211-ops.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/mac80211-ops.c`
- Purpose: defines the ath5k `ieee80211_ops` surface and bridges mac80211 callbacks into ath5k hardware/queue/beacon/filter/key logic.
- Important symbols: callback implementations `ath5k_tx`, `ath5k_add_interface`, `ath5k_remove_interface`, `ath5k_config`, `ath5k_bss_info_changed`, `ath5k_configure_filter`, `ath5k_set_key`, `ath5k_conf_tx`, `ath5k_get_survey`, `ath5k_set_coverage_class`, `ath5k_{set,get}_antenna`, `ath5k_{set,get}_ringparam`, and the exported `ath5k_hw_ops`.
- Configuration behavior: interface admission is constrained by beacon-buffer count and a one-IBSS-only rule; queue params map mac80211 `aifs/cw/txop` into `ath5k_txq_info`; RX filter logic merges mac80211 FIF flags, operating mode, and ath5k-specific multi-STA/AP behavior; encryption support depends on module params and hardware crypto caps.
- Dependencies: mac80211 core types/APIs, ath5k internals from `base.h` and `ath5k.h`, and many lower-level helpers from queue, beacon, PCU, key-cache, TSF, and survey/cycle-counter code not shown here.
- Integration role: this is the main upper boundary of the driver. It translates kernel wireless stack state changes into ath5k register/queue updates and manages driver bookkeeping across virtual interfaces.
- Risks: concurrency is split between `mutex_lock(&ah->lock)` for configuration and `spin_lock_bh(&ah->block)` for beacon updates; interface-mode restrictions are enforced in software and can reject valid-looking mac80211 requests; RX filter behavior includes pragmatic promiscuous-mode fallbacks for multi-STA ARP issues; key handling intentionally pushes some IV/MIC work back to the stack.
- Study notes: read this as the control-plane counterpart to DMA/PCU code. The `ath5k_hw_ops` table is the quickest map of implemented versus unsupported mac80211 features.
