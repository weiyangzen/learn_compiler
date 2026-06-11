# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ath9k.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ath9k.h`
- Purpose: main internal ath9k driver header defining core state, queue/buffer structures, feature flags, helper macros, and cross-module function prototypes.
- Important symbols/configuration: `struct ath_softc` is the central device state; TX/RX path types include `ath_txq`, `ath_buf`, `ath_rxbuf`, `ath_atx_tid`, `ath_tx`, `ath_rx`; channel-context support lives in `ath_chanctx`, `ath_chanctx_sched`, and `ath_offchannel`; feature-gated blocks depend on `CONFIG_ATH9K_CHANNEL_CONTEXT`, `CONFIG_ATH9K_BTCOEX_SUPPORT`, `CONFIG_ATH9K_WOW`, `CONFIG_ATH9K_HWRNG`, `CONFIG_MAC80211_LEDS`, and `CONFIG_ATH9K_TX99`.
- Dependencies: pulls in Linux networking/device headers and local ath9k headers (`common.h`, `debug.h`, `mci.h`, `dfs.h`); types depend heavily on mac80211 (`ieee80211_*`) and kernel concurrency primitives (`spinlock_t`, `timer_list`, `work_struct`, `completion`).
- Integration role: this is the ABI hub for ath9k’s .c files. It standardizes descriptor handling, aggregation bookkeeping, beacon/channel-context flow, BT coexistence, WoW, LEDs, RNG, and PCI/AHB entry points.
- Risks: many macros encode non-obvious protocol/hardware assumptions (`ATH_BA_INDEX`, `ATH_AGGR_GET_NDELIM`, descriptor boundary checks); `ath_node_to_tid()` assumes valid `txq->drv_priv` layout and `BUG_ON(!vif)`; compile-time feature stubs change behavior shape significantly, so callsites must tolerate no-op implementations.
- Study notes: `struct ath_softc` is the best entry point for code reading because it reveals subsystem ownership; the TX aggregation types (`ath_atx_tid`, `ath_buf_state`, queue macros) and channel-context state machines are the densest logic-bearing interfaces in this header.
