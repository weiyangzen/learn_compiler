# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_sta_mgt.c

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_sta_mgt.c`
- Purpose: station object lifecycle and lookup layer: fixed-pool allocation, hash insertion, timer setup/teardown, broadcast/multicast pseudo-station setup, and ACL checking.
- Important symbols: `_rtw_init_stainfo()`, `_rtw_init_sta_priv()`, `rtw_alloc_stainfo()`, `rtw_free_stainfo()`, `rtw_free_all_stainfo()`, `rtw_get_stainfo()`, `rtw_init_bcmc_stainfo()`, `rtw_access_ctrl()`.
- Dependencies/config: relies on driver-global limits like `NUM_STA`; uses `vzalloc()`-backed aligned pools, Linux lists/spinlocks/timers, reorder-control structures, and helpers from TX/RX subsystems (`_rtw_init_sta_xmit_priv()`, `_rtw_init_sta_recv_priv()`, `rtw_free_xmitframe_queue()`, `rtw_free_recvframe()`, `rtw_alloc_macid()`/`rtw_release_macid()`).
- Integration role: central registry for peer state. TX, RX, security, BA reordering, and AP power-save logic all depend on `sta_info` objects and the `sta_hash[]` lookup path.
- Risks: station state is shared across many subsystems, so lock discipline matters; this file mixes `sta_hash_lock`, per-station locks, TX locks, and pending-queue locks. `kfree_all_stainfo()` is effectively a placeholder/no-op beyond list walking. `asoc_sta_count` is bumped on allocation and decremented on free, so it tracks occupied station slots, not strictly authenticated/associated peers.
- Study notes: the broadcast/multicast station is special-cased by normalizing multicast lookups to `ff:ff:ff:ff:ff:ff`; also note that each `sta_info` owns 16 reorder timers and 4 AC TX queues, which explains why teardown is long.
