# Research: sources/bpf-next/net/core/dev_addr_lists.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dev_addr_lists.c`
- Purpose: implements hardware address list storage and synchronization for netdevices, covering primary device addresses plus secondary unicast and multicast lists.
- Core data structure logic: address entries live in both an RCU list and an rbtree keyed by `addr` and `type`. Helpers like `__hw_addr_add_ex()`, `__hw_addr_del_entry()`, and `__hw_addr_lookup()` maintain refcounts, `global_use`, `synced`, and `sync_cnt`.
- Sync model: `__hw_addr_sync*()` / `__hw_addr_unsync*()` synchronize logical software lists to device/hardware state, while `__hw_addr_sync_dev()` and `__hw_addr_ref_sync_dev()` call driver callbacks. `sync_cnt` tracks hardware-installed state separately from logical references.
- Async RX-mode path: `__dev_set_rx_mode()` either updates inline or queues work via `rx_mode_work`. For drivers with `ndo_set_rx_mode_async`, the code snapshots UC/MC lists, lets the driver mutate snapshots, then reconciles deltas back into the real lists with `__hw_addr_list_reconcile()`.
- Integration role: primary device address APIs (`dev_addr_init`, `dev_addr_flush`, `dev_addr_add`, `dev_addr_del`, `dev_addr_mod`) are used by core device lifecycle; UC/MC APIs (`dev_uc_*`, `dev_mc_*`) are the netdevice-facing list management layer; `netif_rx_mode_sync()` is the bridge that forces deferred async RX-mode work to complete synchronously when userspace-visible atomicity matters.
- Dependencies: uses RTNL for primary device address changes, `netif_addr_lock[_bh]()` for UC/MC list protection, notifier calls for `NETDEV_CHANGEADDR`, workqueues for deferred RX-mode uploads, and the tracker API for queued netdev references.
- Risks/study notes: `dev_addr_check()` protects the invariant that `dev->dev_addr` points into the first list entry, so direct writes to `dev->dev_addr` corrupt rbtree ordering. Snapshot/reconcile logic intentionally tolerates concurrent add/remove races, but it is subtle: stale entries can be reinserted solely to ensure later hardware unsync.
