# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_xmit.c

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_xmit.c`
- Purpose: transmit-side core: pool allocation for frames/buffers, packet attribute derivation from Ethernet skbs, 802.11 header construction, fragmentation/LLC insertion, software MIC/encryption hookup, queue classification, AP power-save buffering, and the xmit worker thread helpers.
- Important symbols: init/free paths (`_rtw_init_xmit_priv()`, `_rtw_free_xmit_priv()`), attribute builders (`update_attrib*()`), frame assembly (`rtw_make_wlanhdr()`, `rtw_xmitframe_coalesce()`, `rtw_mgmt_xmitframe_coalesce()`), queueing (`rtw_xmit_classifier()`, `rtw_xmit()`), buffer allocators (`rtw_alloc_xmitbuf*()`, `rtw_alloc_xmitframe*()`), and sleep-STA handling (`xmitframe_enqueue_for_sleeping_sta()`, `stop_sta_xmit()`, `wakeup_sta_to_xmit()`).
- Dependencies/config: uses Linux skbs/completions/locks, station lookup from `rtw_sta_mgt.c`, security helpers from `rtw_security.c`, and HAL hooks like `rtw_hal_xmit()`, `rtw_hal_xmitframe_enqueue()`, `rtw_hal_init_xmit_priv()`. Behavior is driven by `pkt_attrib` fields, QoS state, registry settings, and firmware state bits.
- Integration role: main TX datapath. It converts host Ethernet frames into driver-owned 802.11 frames, chooses security/QoS/queue metadata, and hands work to hardware/HAL queues; it also implements AP-side buffering for sleeping stations and protected management TX.
- Risks: extremely stateful and concurrency-sensitive. Many paths re-lookup `sta_info` and fail if it changed (`rtw_make_wlanhdr()`, `rtw_xmit_classifier()`, sleep-queue code), so teardown races matter. Management protection handling is split between BIP and CCMP with raw buffer surgery. Fragmentation, IV/ICV placement, and MIC append logic all depend on exact length arithmetic.
- Study notes: the key pipeline is `rtw_xmit()` -> `update_attrib()` -> `rtw_hal_xmit()` with `rtw_xmitframe_coalesce()` used during final assembly. For protected traffic, read `update_attrib_sec_info()` together with `xmitframe_addmic()` and `xmitframe_swencrypt()`.
