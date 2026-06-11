## `sources/bpf-next/drivers/infiniband/core/device.c`
- Purpose: core RDMA/InfiniBand device registry and lifecycle manager. It owns device/client xarrays, registration and teardown flow, per-netns exposure, compat devices, netdev association, event dispatch, and module init/exit.
- Important symbols/configuration: `devices`, `clients`, `rdma_nets` xarrays; marks `DEVICE_REGISTERED`, `DEVICE_GID_UPDATES`, `CLIENT_REGISTERED`, `CLIENT_DATA_REGISTERED`; workqueues `ib_wq`, `ib_unreg_wq`, `ib_comp_wq`, `ib_comp_unbound_wq`; module param `netns_mode` via `ib_devices_shared_netns`.
- Dependencies: driver callbacks in `struct ib_device_ops`; RDMA netlink (`rdma_nl_*`), security cache, MAD/SA/address init, rdmacg, GID/cache/counter helpers, Linux device model, per-net ops, netdevice notifier, xarray/RCU/refcount primitives.
- Integration role: low-level HCAs call `_ib_alloc_device()`, `ib_set_device_ops()`, `ib_register_device()`, and unregister paths; upper-layer clients register with `ib_register_client()` and get add/remove callbacks; userspace and netlink enumerate devices via marks and namespace checks; RoCE/netdev events feed GID and port-state handling.
- Risks: extremely lock- and refcount-heavy; correctness depends on `devices_rwsem`, `clients_rwsem`, `client_data_rwsem`, RCU, and device refs staying in sync. Namespace moves, compat-device mirroring, and async unregister create many race surfaces. Public helpers often assume provider callbacks obey lifetime contracts.
- Study notes: focus on `assign_name() -> setup_device() -> enable_device_and_get() -> ib_device_notify_register()` for bring-up, and `__ib_unregister_device() -> disable_device() -> ib_dealloc_device()` for teardown. `ib_device_set_netdev()` plus `ndev_hash` is the key bridge from RDMA ports to netdev-triggered events.

## `sources/bpf-next/drivers/infiniband/core/frmr_pools.c`
- Purpose: FRMR handle pooling for RDMA MRs, with per-key pools, lazy creation, reuse, pinning targets, and aging/destruction of idle handles.
- Important symbols/configuration: `FRMR_POOLS_DEFAULT_AGING_PERIOD_SECS`; queue helpers `push_handle_to_queue_locked()` / `pop_handle_from_queue_locked()`; `age_pinned_pool()` and delayed work `pool_aging_work`; public API `ib_frmr_pools_init()`, `ib_frmr_pools_cleanup()`, `ib_frmr_pools_set_aging_period()`, `ib_frmr_pools_set_pinned()`, `ib_frmr_pool_pop()`, `ib_frmr_pool_push()`.
- Dependencies: `struct ib_frmr_pool_ops` from the driver for `build_key`, `create_frmrs`, `destroy_frmrs`; `ib_check_mr_access()` validation; rb-tree for pool lookup; single-thread aging workqueue.
- Integration role: attaches to `device->frmr_pools`; pools are keyed by access/ATS/vendor/block-count attributes so repeated MR creation can reuse provider handles instead of recreating FRMRs each time.
- Risks: cleanup explicitly assumes no concurrent FRMR ops, so callers must serialize teardown correctly. Allocation failures happen in atomic context. In `ib_frmr_pools_set_pinned()`, a mid-loop failure after `create_frmrs()` can leave some created handles not queued or destroyed, so partial-leak behavior is worth auditing.
- Study notes: two queues matter: `queue` is hot/free inventory, `inactive_queue` is one aging epoch older. `compare_keys()` intentionally treats some larger `num_dma_blocks` handles as equivalent if within 2x of requested size.

## `sources/bpf-next/drivers/infiniband/core/frmr_pools.h`
- Purpose: internal structure definitions for FRMR pool implementation.
- Important symbols/configuration: `NUM_HANDLES_PER_PAGE`; `struct frmr_handles_page`; `struct frmr_queue` with `pages_list`, `num_pages`, `ci`; `struct ib_frmr_pool` with rb-tree node, queues, spinlock, aging work, `max_in_use`, `in_use`, `pinned_handles`; `struct ib_frmr_pools` with global rb-root, rwlock, ops, workqueue, aging period.
- Dependencies: public FRMR key/ops types from `<rdma/frmr_pools.h>`, kernel rb-tree, workqueue, page size.
- Integration role: shared private ABI between `frmr_pools.c` and any core code that needs `device->frmr_pools` internals.
- Risks: queue depth mixes `u32 num_pages` with `unsigned long ci`; size assumptions depend on page-sized packing. No embedded lifetime guard beyond caller discipline.
- Study notes: handle storage is page-backed but logically LIFO within queues; pool identity is entirely in `struct ib_frmr_key`.

## `sources/bpf-next/drivers/infiniband/core/ib_core_uverbs.c`
- Purpose: shared uverbs mmap infrastructure for mapping device memory into userspace and tracking those mappings across hot-unplug/disassociation.
- Important symbols/configuration: `rdma_umap_priv_init()`, `rdma_user_mmap_io()`, mmap entry lookup helpers, `rdma_user_mmap_entry_insert[_range]()`, `rdma_user_mmap_entry_remove()`, `rdma_user_mmap_entry_put()`, `rdma_udata_to_dev()`.
- Dependencies: `ib_uverbs_file`, `ib_ucontext`, `rdma_user_mmap_entry`, xarray `mmap_xa`, SRCU disassociate lock, DMA-BUF reservation/invalidation for revocation.
- Integration role: providers create `rdma_user_mmap_entry` records, return offsets to userspace, then use these helpers in their `mmap()` path. Core tracks live VMAs so unplug can revoke mappings safely instead of leaving userspace pointing at vanished BAR pages.
- Risks: lifecycle is subtle: `driver_removed`, xarray occupancy across multiple pages, and extra refs for live VMAs must all line up. Drivers must call from the expected locked context (`disassociate_srcu`) and use returned offsets as byte offsets in userspace.
- Study notes: `rdma_user_mmap_entry_insert_range()` reserves contiguous pgoff slots under both `umap_lock` and `xa_lock` to avoid racing allocators. `rdma_user_mmap_entry_free()` erases the entire occupied range only after the final ref drops.

## `sources/bpf-next/drivers/infiniband/core/iter.c`
- Purpose: scatterlist block iterator for RDMA DMA blocks.
- Important symbols/configuration: `__rdma_block_iter_start()` zeroes the iterator, stores SG state, and derives `__pg_bit` from caller-supplied `pgsz`; `__rdma_block_iter_next()` advances to the next DMA block boundary and updates `__dma_addr` / SG cursor state.
- Dependencies: SG DMA helpers (`sg_dma_address`, `sg_dma_len`, `sg_next`), exported via `<rdma/iter.h>`.
- Integration role: utility for drivers/core code that need to walk DMA-mapped SGs in fixed-size blocks without open-coding segment-crossing logic.
- Risks: caller must supply a valid nonzero block size and a DMA-mapped SG list; there is no internal validation that `pgsz` is power-of-two.
- Study notes: the iterator does not return data payload, only cursor progress and current DMA base. The loop consumes whole SG fragments until the current block span is satisfied.

## `sources/bpf-next/drivers/infiniband/core/iwcm.c`
- Purpose: kernel iWARP CM implementation: CM ID creation, connect/listen/accept/reject/disconnect flows, provider event marshaling, and port-mapper interaction.
- Important symbols/configuration: state machine around `enum iw_cm_state`; ordered workqueue `iwcm_wq`; preallocated `struct iwcm_work`; sysctl `net/iw_cm/default_backlog`; netlink callback table `iwcm_nl_cb_table`.
- Dependencies: provider `iw_*` ops in `ib_device_ops` (`iw_connect`, `iw_accept`, `iw_get_qp`, `iw_create_listen`, `iw_destroy_listen`, `iw_reject`, ref ops), iWARP port mapper helpers, RDMA netlink, QP modification helpers.
- Integration role: sits between iWARP providers and CM consumers. Providers raise events through `cm_event_handler()`, which queues them so client callbacks can sleep or call back into CM safely. Active and passive connection setup both run through this state machine.
- Risks: many `BUG()` / `BUG_ON()` assertions on unexpected states; invalid provider event ordering will crash. Destroy/disconnect paths depend on `IWCM_F_CONNECT_WAIT` wakeups and refcounted queued events to avoid UAF. Work item preallocation means backlog sizing matters for interrupt-context reliability.
- Study notes: event flow is `cm_event_handler()` -> `cm_work_handler()` -> `process_event()`. Passive connection requests clone a new `iw_cm_id`; active and passive established handling both clear `CONNECT_WAIT` before invoking user callbacks to avoid deadlocks.

## `sources/bpf-next/drivers/infiniband/core/iwcm.h`
- Purpose: private state definitions for iWARP CM.
- Important symbols/configuration: `enum iw_cm_state` lifecycle states; `struct iwcm_id_private` embedding public `iw_cm_id` plus state, flags, `qp`, completion/waitqueue, spinlock, refcount, and preallocated work list.
- Dependencies: public iWARP CM types and provider-owned `ib_qp`.
- Integration role: backing object for every CM ID used by `iwcm.c`.
- Risks: flag values are plain bit numbers (`IWCM_F_DROP_EVENTS`, `IWCM_F_CONNECT_WAIT`) and must remain consistent with bitops usage.
- Study notes: the public `iw_cm_id` is the first field, so most code container-ofs between public and private forms.

## `sources/bpf-next/drivers/infiniband/core/iwpm_msg.c`
- Purpose: user-kernel netlink protocol implementation for the iWARP port mapper daemon (`iwpmd`): registration, local mapping add/remove, remote mapping query, hello/version negotiation, and response handlers.
- Important symbols/configuration: globals `iwpm_ulib_version`, `iwpm_user_pid`, `echo_nlmsg_seq`; request senders `iwpm_register_pid()`, `iwpm_add_mapping()`, `iwpm_add_and_query_mapping()`, `iwpm_remove_mapping()`; callback handlers `iwpm_*_cb`; per-message nla policies.
- Dependencies: helper layer in `iwpm_util.*`, RDMA netlink multicast/unicast, port-map UAPI types from `<rdma/iw_portmap.h>`, `init_net`.
- Integration role: used by `iwcm.c` to translate CM socket tuples through userspace mapping logic, especially when NAT/port-mapping is involved.
- Risks: all state is global, not per-device or per-netns. Many failure cases intentionally degrade to “no mapper available” by returning 0, which avoids hard failure but can hide integration problems. Correct operation depends on seq-number matching and userspace ABI version checks.
- Study notes: registration is a handshake: register PID, then later mapping/query/remove messages use `iwpm_user_pid`. Remote peer info can arrive asynchronously via `iwpm_remote_info_cb()` and is stored for later passive-side lookup.

## `sources/bpf-next/drivers/infiniband/core/iwpm_util.c`
- Purpose: storage and helper layer for iWARP port-mapper integration: request tracking, map/remap hash tables, remote-info cache, netlink encode/parse utilities, and bulk mapinfo replay to userspace.
- Important symbols/configuration: global request list `iwpm_nlmsg_req_list`; hash tables `iwpm_hash_bucket` and `iwpm_reminfo_bucket`; registration state `iwpm_admin`; helpers `iwpm_create_mapinfo()`, `iwpm_remove_mapinfo()`, `iwpm_add_remote_info()`, `iwpm_get_remote_info()`, `iwpm_get_nlmsg_request()`, `iwpm_wait_complete_req()`, `iwpm_send_mapinfo()`, `iwpm_send_hello()`.
- Dependencies: jhash, netlink parsing helpers, RDMA netlink send routines, spinlocks, semaphores, hash lists.
- Integration role: shared utility backend for `iwpm_msg.c` and `iwcm.c`; it persists mappings long enough to sync a restarted userspace daemon and matches async replies back to waiting callers.
- Risks: global singleton design means no namespace isolation. Hash tables are only protected by coarse spinlocks. `iwpm_wait_complete_req()` converts timeouts to `-EINVAL`, which loses error specificity. Replay path in `iwpm_send_mapinfo()` is complex and split across multiple SKBs.
- Study notes: mapinfo is keyed by local+mapped address pairs; remote-info is keyed by mapped local+mapped remote pairs. Requests use refcounted list nodes plus a semaphore to bridge async netlink callbacks to synchronous callers.

## `sources/bpf-next/drivers/infiniband/core/iwpm_util.h`
- Purpose: declarations and shared constants for the iWARP port-mapper helper layer.
- Important symbols/configuration: timeout/retry constants `IWPM_NL_TIMEOUT`, `IWPM_MAPINFO_SKB_COUNT`, PID sentinel values, registration flags, structs `iwpm_nlmsg_request`, `iwpm_mapping_info`, `iwpm_remote_info`, `iwpm_admin_data`, inline `iwpm_validate_nlmsg_attr()`.
- Dependencies: netlink, RDMA portmap UAPI, kernel sync primitives, sockaddr storage.
- Integration role: private header used by `iwpm_msg.c` and `iwpm_util.c`; it defines the in-kernel bookkeeping objects behind the netlink protocol.
- Risks: registration flags are bitmask-style and callers must use them consistently. Comments promise some semantics that depend on external callers rather than type enforcement.
- Study notes: the API surface is synchronous from the caller’s perspective, but most operations are backed by async netlink request objects tracked here.

## `sources/bpf-next/drivers/infiniband/core/lag.c`
- Purpose: choose a transmit slave for RoCE over bonded/LAG netdevices by hashing a synthetic UDP/IP/Ethernet packet derived from RDMA address-handle attributes.
- Important symbols/configuration: `rdma_build_skb()` constructs minimal L2/L3/L4 headers; `rdma_get_xmit_slave_udp()` calls `netdev_get_xmit_slave()`; public helpers `rdma_lag_get_ah_roce_slave()` and `rdma_lag_put_ah_roce_slave()`.
- Dependencies: AH/GID cache data (`sgid_attr`, `dmac`, flow label), bonding helpers (`netif_is_bond_master`, `netdev_get_xmit_slave`), RoCE v2 UDP port constant, GID-to-L2 helper `rdma_read_gid_l2_fields()`.
- Integration role: lets RDMA providers/core map a RoCE AH onto the same slave-selection logic the net stack would use for a bonded uplink, preserving hashing consistency.
- Risks: only applies to RoCE UDP encapsulation with nonzero flow label; otherwise returns `NULL`. Packet headers are synthetic and only as complete as needed for hashing, so callers should not treat the SKB as a real transmit buffer.
- Study notes: master netdev comes from the SGID’s bound netdev. If that netdev is not a bond master, no slave override is returned.
