## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib.h`
- Purpose: central ABI/internal header for IPoIB; defines wire/header sizes, queue limits, flag bits, main private structs, and function contracts shared across datapath, multicast, CM, netlink, and VLAN code.
- Important symbols/configuration: `IPOIB_ENCAP_LEN`, `IPOIB_PSEUDO_LEN`, `IPOIB_CM_MTU`, ring sizes, flush levels, neighbor/multicast/path limits, and many `IPOIB_FLAG_*` bits drive device lifecycle. `IPOIB_OP_RECV` and conditional `IPOIB_OP_CM` are embedded in work request IDs to demux CQ completions.
- Core data structures: `ipoib_dev_priv` owns netdev state, QPs/CQs/PD, work items, path/multicast trees, neighbor hash, and optional CM state. `ipoib_path`, `ipoib_neigh`, `ipoib_mcast`, `ipoib_ah`, `ipoib_cm_{tx,rx,dev_priv}` model path resolution, neighbor caching, multicast joins, AH lifetime, and connected-mode endpoints.
- Dependencies/integration: tightly coupled to Linux netdev/NAPI/SKB APIs and RDMA verbs/SA/CM APIs. Inline helpers like `ipoib_priv()`, `skb_add_pseudo_hdr()`, `ipoib_build_sge()`, and CM feature stubs hide backend differences from callers.
- Risks/study notes: many structures are shared under mixed locking (`tx_lock`, `priv->lock`, RCU, mutexes, completions), so lifetime rules matter more than field meaning. The `#ifdef CONFIG_INFINIBAND_IPOIB_CM/DEBUG` blocks materially change behavior and available helpers; read this header first before following any `.c` file.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_cm.c`
- Purpose: implements IPoIB connected mode over InfiniBand CM/RC QPs, including connection setup/teardown, CM RX/TX rings, SRQ vs non-SRQ receive handling, PMTU feedback, and stale connection reaping.
- Important symbols/configuration: module param `ipoib_max_conn_qp` limits non-SRQ RC QPs; `IPOIB_CM_RX_*` timers drive LRU aging and teardown; `IPOIB_CM_COPYBREAK` copies small RX payloads into linear SKBs; `IPOIB_CM_IETF_ID` forms CM service IDs.
- Integration role: called from CQ polling in `ipoib_ib.c`, path/neighbor logic in `ipoib_main.c`, and transport setup in `ipoib_verbs.c`. It exposes sysfs `mode` via `ipoib_cm_add_mode_attr()` and switches RC traffic on per-neighbor basis using `ipoib_cm_create_tx()`/`ipoib_cm_send()`.
- Dependencies: RDMA CM (`ib_cm_*`), verbs (`ib_create_qp`, `ib_post_{recv,send}`), SA path data, Linux ICMP/ICMPv6 for too-big notifications, SKB/page/DMA APIs, and the device workqueue for async start/reap/drain tasks.
- Risks: completion/error handling is subtle. RX teardown depends on moving QPs through `ERR`/`LAST_WQE_REACHED`/drain states; timeout paths force cleanup if hardware wedges. TX completion counts packets even on failed WCs, noted by the inline FIXME. Lifetime of `tx->neigh` and list movement under `priv->lock` is a key study area.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ethtool.c`
- Purpose: provides ethtool visibility/control for IPoIB devices: driver info, RX CQ moderation, software stats export, and link speed reporting derived from IB port attributes.
- Important symbols/configuration: `ipoib_gstrings_stats[]` maps exported stat names to `rtnl_link_stats64` offsets; coalescing state is stored in `priv->ethtool`; `ib_speed_enum_to_int()` translates IB link speeds to ethtool units.
- Integration role: `ipoib_set_ethtool_ops()` is called from `ipoib_setup_common()`, making these ops part of every IPoIB netdev. `ipoib_set_coalesce()` applies moderation to `priv->recv_cq` via `rdma_set_cq_moderation()`.
- Dependencies: standard ethtool/netdev interfaces plus RDMA helpers `ib_get_device_fw_str()`, `ib_query_port()`, and width/speed enum conversion helpers.
- Risks/study notes: stats are read from legacy `dev->stats`, not from a custom 64-bit counter block. Link speed is inferred as `lane_speed * width`; if `ib_query_port()` or enum conversion fails, callers get `-EINVAL` or unknown speed.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_fs.c`
- Purpose: debugfs support for inspecting multicast group cache and SA path cache when `CONFIG_INFINIBAND_IPOIB_DEBUG` is enabled.
- Important symbols/configuration: creates a root debugfs dir `ipoib`; per-netdev files are `<ifname>_mcg` and `<ifname>_path`. `format_gid()` renders GIDs, and seq iterators delegate to `ipoib_mcast_iter_*` / `ipoib_path_iter_*`.
- Integration role: `ipoib_register_debugfs()`/`ipoib_unregister_debugfs()` are called at module init/exit, while per-device file creation/removal is triggered by notifier flows in `ipoib_main.c`.
- Dependencies: Linux debugfs and seq_file APIs; relies entirely on iterator helpers implemented elsewhere rather than walking driver internals directly.
- Risks/study notes: this file is read-only plumbing, but correctness depends on iterator snapshot semantics in other files. Output is diagnostic, not stable ABI.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ib.c`
- Purpose: implements the datagram-mode IB datapath and common CQ/NAPI plumbing: AH lifecycle, UD RX/TX DMA mapping, CQ polling, send completions, queue recovery, flush handling, and IB device up/down/open/stop flows.
- Important symbols/configuration: conditional `data_debug_level` module param, `ipoib_qp_state_validate_work()` to recover SQE QPs back to RTS, `ipoib_napi_schedule_work()` to force send-NAPI when the queue is stopped, and flush entry points `ipoib_ib_dev_flush_{light,normal,heavy}`.
- Integration role: this is the runtime bridge between netdev operations in `ipoib_main.c` and verbs resources created in `ipoib_verbs.c`. RX/TX pollers dispatch CM vs UD completions using WRID flag bits from `ipoib.h`.
- Dependencies: Linux SKB/GSO/NAPI APIs, RDMA CQ/QP verbs, netdev queue control, multicast/path flush helpers, and `rn_ops` callbacks from the underlying RDMA netdev implementation.
- Risks: many recovery paths are timeout-based and will forcibly unmap/free pending WRs if CQ drain stalls. `ipoib_send()` mutates GSO SKBs with `skb_pull()`, so caller expectations around headroom and checksum/offload support matter. Flush logic mixes admin state, port/GID/P_Key updates, and multicast/path invalidation; sequencing bugs here would be disruptive.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_main.c`
- Purpose: primary IPoIB netdev driver glue: module init/exit, IB client registration, netdev ops, neighbor/path caches, transmit path, sysfs attributes, child interface management hooks, and device allocation/init/uninit.
- Important symbols/configuration: module params `ipoib_sendq_size`, `ipoib_recvq_size`, optional `ipoib_debug_level`; main netdev ops tables for PF/VF and lower-level default ops; global workqueue `ipoib_workqueue`; sysfs attributes `pkey`, `umcast`, `create_child`, `delete_child`, overloaded `dev_id`.
- Integration role: orchestrates everything. It allocates `ipoib_dev_priv`, initializes RDMA netdev integration, routes unicast/multicast TX through neighbor/path logic, manages parent/child interfaces, and registers one netdev per IB port via `ib_client`.
- Dependencies: heavy use of Linux netdevice core, rtnl and upper/lower device APIs, address resolution helpers, SA client registration, and all other local IPoIB modules.
- Risks: this file carries most lifetime/locking complexity. Neighbor hash uses RCU plus explicit refcounts and delayed GC; path records combine RB tree membership, async SA queries, AH replacement, and queued SKBs. Mode switching (`ipoib_set_mode`) intentionally drops and reacquires RTNL in a nontrivial way; child interface registration/unregistration also has delicate error flows.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_multicast.c`
- Purpose: manages IPoIB multicast state, including broadcast group setup, SA joins/leaves, send-only multicast emulation, multicast restart on address list changes, and debug iterators.
- Important symbols/configuration: optional `mcast_debug_level`; `SENDONLY_FULLMEMBER_JOIN` enables special join requests; backoff is exponential via `IPOIB_MAX_BACKOFF_SECONDS`; queue caps are enforced by `IPOIB_MAX_MCAST_QUEUE`.
- Integration role: started/stopped from device up/down flows in `ipoib_ib.c`; transmit path calls `ipoib_mcast_send()` from `ipoib_main.c`; neighbor cleanup and multicast flush interact closely when paths or devices are torn down.
- Dependencies: IB SA multicast APIs, RDMA AH creation, netdev multicast address list APIs, SKB queues, and the driver’s per-device workqueue.
- Risks: broadcast join completion is the gate for broader multicast progress and carrier-on. Send-only groups intentionally persist even after failed joins, with packet drops after limited retries. The code relies on careful transitions among `BUSY`, `ATTACHED`, `SENDONLY`, and `FOUND` flags to avoid duplicate joins or stale entries.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_netlink.c`
- Purpose: registers `rtnl_link_ops` for `ipoib` links, enabling netlink creation of child IPoIB interfaces and netlink-based inspection/modification of P_Key, mode, and UMCAST settings.
- Important symbols/configuration: `ipoib_policy[]` validates `IFLA_IPOIB_{PKEY,MODE,UMCAST}` as `NLA_U16`; `ipoib_link_ops` supplies `newlink`, `dellink`, `changelink`, `fill_info`, and queue-count sizing.
- Integration role: `ipoib_netlink_init()`/`fini()` are called at module init/exit. `ipoib_new_child_link()` bootstraps a child by calling `ipoib_intf_init()` then `__ipoib_vlan_add()`, reusing VLAN-child logic for RTNL-created devices.
- Dependencies: rtnetlink, netlink attribute APIs, netdevice indexing, and local IPoIB helpers like `ipoib_set_mode()` and `ipoib_set_umcast()`.
- Risks/study notes: `ipoib_changelink()` calls `ipoib_set_mode()` using the same string interface as sysfs, so mode-change side effects are shared. Child creation refuses nesting under an existing child interface.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_verbs.c`
- Purpose: allocates and configures low-level verbs objects for IPoIB: QPs, CQs, multicast attach/detach, and QP state transitions for the UD transport.
- Important symbols/configuration: `ipoib_init_qp()` moves the main UD QP through `INIT -> RTR -> RTS`; `ipoib_transport_dev_init()` sizes CQs to include CM overhead and selects QP create flags such as `IB_QP_CREATE_IPOIB_UD_LSO`, loopback blocking, and netdev-use flags based on device/kernel capabilities.
- Integration role: invoked from device init/cleanup paths in `ipoib_main.c`; returns the verbs resources later used by `ipoib_ib.c` and `ipoib_cm.c`. `ipoib_event()` translates IB async events into light/normal/heavy flush work.
- Dependencies: RDMA verbs/CQ/QP APIs, driver capability flags, and CM init/cleanup from `ipoib_cm.c`.
- Risks: CQ sizing depends on whether CM init succeeded and whether SRQ exists; underestimation would be serious. Event handling deliberately maps different IB events to different flush severities, so understanding those restart scopes is important for debugging device churn.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_vlan.c`
- Purpose: implements child IPoIB interface creation/deletion keyed by P_Key, including legacy sysfs-based VLAN-style children and shared registration helpers used by netlink.
- Important symbols/configuration: `__ipoib_vlan_add()` is the common registration path; `IPOIB_LEGACY_CHILD` vs `IPOIB_RTNL_CHILD` changes uniqueness rules and sysfs exposure; sysfs `parent` is only created for legacy children.
- Integration role: called from sysfs handlers in `ipoib_main.c` and from `ipoib_netlink.c` for RTNL-created children. Deletion is deferred to global workqueue because sysfs callbacks cannot safely call `unregister_netdev()` while interacting with RTNL/sysfs teardown.
- Dependencies: netdevice registration APIs, capability checks, RTNL locking, workqueues, and the parent’s `child_intfs` list.
- Risks: legacy children must have unique P_Keys because sysfs deletion identifies by P_Key only; RTNL children do not share that restriction. Error handling is careful because `register_netdevice()` may or may not invoke `priv_destructor`, so callers must respect the comments around ownership.

## `sources/bpf-next/drivers/infiniband/ulp/iser/Kconfig`
- Purpose: Kconfig entry for the iSER upper-layer protocol driver.
- Important symbols/configuration: `CONFIG_INFINIBAND_ISER` is tristate, depends on `SCSI && INET && INFINIBAND_ADDR_TRANS`, and selects `SCSI_ISCSI_ATTRS`.
- Integration role: controls whether the iSER module/object is built and exposed in kernel configuration menus as “iSCSI Extensions for RDMA (iSER)”.
- Risks/study notes: this file is purely build/config metadata; the only visible ABI implication here is dependency gating and module presence.

## `sources/bpf-next/drivers/infiniband/ulp/iser/Makefile`
- Purpose: build recipe for the iSER module.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_ISER) += ib_iser.o`; the composite object is built from `iser_verbs.o`, `iser_initiator.o`, `iser_memory.o`, and `iscsi_iser.o`.
- Integration role: ties the Kconfig symbol to the final `ib_iser` module and reveals the implementation split across verbs, initiator, memory, and iSCSI-facing source files.
- Risks/study notes: useful as a map of subcomponents, but no runtime logic is visible here.
