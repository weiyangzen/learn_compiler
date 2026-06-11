# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/netdev.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/netdev.c`
- Owns netdevice/VIF lifecycle and NAPI glue. It allocates the main interface and auxiliary VIFs, registers/unregisters them with cfg80211, and bridges ndo open/stop to shared device up/down.
- Important symbols: `wil_open()`, `wil_stop()`, `wil_vif_alloc()`, `wil_vif_add()/remove()`, `wil_if_alloc()/add()/remove()/free()`, plus RX/TX NAPI pollers for legacy DMA and EDMA.
- Dependencies: `main.c` for `wil_up/down` and disconnect, `txrx.h` handlers, cfg80211/wiphy registration, ethtool ops, and P2P/probe-client work items defined elsewhere.
- Integration role is the network-facing shell around the hardware: it creates `wil->main_ndev`, tracks `wil->vifs[]`, owns `wil->napi_ndev`, and initializes per-VIF timers/work used by connection, scan, and P2P flows.
- Risks: active-interface checks determine whether shared hardware is really started/stopped; VIF removal must null pointers only after cfg80211 teardown and NAPI synchronization to avoid use-after-free on async RX/TX paths.
- Study notes: EDMA and legacy modes only diverge in NAPI poll callbacks here; the rest of netdev lifecycle is mostly common.
