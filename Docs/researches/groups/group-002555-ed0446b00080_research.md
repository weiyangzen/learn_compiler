## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.c`
- Implements the software side of HTB offload for mlx5e QoS trees. Core state is `struct mlx5e_qos_node` (tree node with `parent`, rate/share/ceil, firmware `hw_id`, Linux `classid`, queue `qid`) and `struct mlx5e_htb` (classid hash, used-qid bitmap, device pointers).
- Main flows: root lifecycle (`mlx5e_htb_root_add/del`), leaf create/delete/convert-to-inner/modify, queue lookup for datapath (`mlx5e_htb_get_txq_by_classid`), and leaf enumeration for SQ management. Depends heavily on `../qos.h`, queue activation helpers, RCU/hash APIs, and firmware node ops like `mlx5_qos_create_*`. Risks: mixed RCU/mutex/bitmask coordination, qid reuse/move logic during delete, non-fatal firmware destroy failures, and rate/ceil conversion edge cases (`bw_share==0` means “>100%/invalid” in practice).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.h`
- Public HTB interface for the `en` layer: leaf enumeration, current leaf count, classid→TXQ lookup, TC HTB operations, and allocator/init/cleanup entry points. `MLX5E_QOS_MAX_LEAF_NODES` hard-caps software-visible leaves at 256.
- Integration role is narrow: this is the contract consumed by `qos.c` and callers handling `tc_htb_qopt_offload`. Study note: it exposes operational APIs but hides `struct mlx5e_htb` internals, so lifecycle/locking expectations must be learned from `htb.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.c`
- Periodically exports per-channel RX/TX byte/packet counters to a Hyper-V VHCA agent. The payload element is `struct mlx5e_hv_vhca_per_ring_stats`; `mlx5e_hv_vhca_stats_work` fills a preallocated buffer and writes it with `mlx5_hv_vhca_agent_write`.
- Control path comes from `mlx5e_hv_vhca_stats_control`, which sets protocol `version`, ring count, and update cadence (`command==0` stops, `0xFFFF` means one-shot, otherwise `command*100ms`). Depends on `lib/hv_vhca.h`/`lib/hv.h`, delayed work, and `priv->channel_stats`. Risks: no rescheduling on write failure, buffer length correctness depends on `stats_nch`, and creation silently no-ops on allocation/agent failure except warning.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.h`
- Tiny feature gate around Hyper-V stats export. When `CONFIG_PCI_HYPERV_INTERFACE` is enabled it exposes real create/destroy APIs; otherwise it compiles to no-op inlines.
- Integration note: callers can invoke unconditionally without sprinkling ifdefs; all behavior differences are pushed into the header.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.c`
- Generic refcounted data↔ID mapper built from an `xarray` plus content hash table. `mapping_add` deduplicates identical `data`, allocates a numeric ID with `xa_alloc`, and reference-counts shared mappings; `mapping_find` is RCU read-side lookup by ID.
- Important extras are delayed ID retirement (`MAPPING_GRACE_PERIOD`, pending list, delayed work) to avoid hardware races when an old ID can still arrive after software removes and reuses it, plus shared contexts keyed by external `id/id_len/type` (`mapping_create_for_id`). Risks: callers must respect `data_size` binary equality semantics, delayed cleanup changes reuse timing, and teardown assumes no users after `mapping_destroy`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.h`
- Declares the generic mapping API and documents the critical delayed-removal rationale: prevent quick remove/add reuse from making old hardware-marked packets resolve to new software meaning.
- Integration role: used anywhere mlx5 needs stable small IDs for hardware metadata. Study note: the comments are the main contract for concurrency and correctness; the header intentionally exposes no struct internals.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.c`
- Deduplicates and lifetime-manages hardware modify-header objects. `struct mlx5e_mod_hdr_handle` caches a key of action bytes plus the resulting `struct mlx5_modify_hdr *`, with refcounting and a completion so concurrent attachers can wait for first allocation.
- Also manages dynamic action-buffer growth via `mlx5e_mod_hdr_alloc/dealloc/get_item`. Depends on firmware caps (`mlx5_modify_header_alloc/dealloc`), hashing over opaque action blobs, and `mod_hdr_tbl` locking. Risks: attach path uses asynchronous “placeholder then complete” semantics, so error cases collapse to `-EREMOTEIO` for waiters; action arrays are raw byte blobs, so size/accounting bugs would be subtle.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.h`
- Defines the action container `struct mlx5e_tc_mod_hdr_acts`, helper macros for static action storage, and the table/attach APIs. `MLX5_MH_ACT_SZ` is ABI-relevant: every action is encoded as fixed-size hardware action bytes.
- The inline `mlx5e_mod_hdr_max_actions()` chooses the capability source by namespace (`FDB` vs NIC RX), which matters for offload limits and buffer expansion logic.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.c`
- Programs firmware “monitor counters” and refreshes NDO stats when monitor events fire. It validates per-device capability, builds `set_monitor_counter` payloads for a fixed 802.3/Q-counter set, arms events, and registers an EQ notifier.
- Integration is with multi-device (`mlx5_sd_for_each_dev`) setups and the driver stats pipeline (`mlx5e_stats_update_ndo_stats`, `update_stats_work`). Risks: fixed counter-set assumptions are hardware-contract-sensitive, no error handling on command exec helpers here, and support requires all sibling devices to pass capability checks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.h`
- Minimal declaration header for monitor-counter support.
- No feature ifdefs here; callers must check `mlx5e_monitor_counter_supported()` before init/cleanup, matching the comments in the implementation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.c`
- Central parameter calculator/builder for RX/TX queues, especially striding RQ/MPWQE/XSK geometry. It computes page shift, UMR mode (`ALIGNED`, `UNALIGNED`, `OVERSIZED`, `TRIPLE`), WQE sizes, stride counts, linear vs non-linear SKB feasibility, queue lengths, stop room, CQ/SQ/RQ register fields, and SHAMPO/LRO-related sizing.
- This file is a dense integration hub: firmware capabilities, XDP/XSK, page-pool behavior, MTU/headroom math, kTLS/IPsec/PSP, CQE compression, and HW register encodings all meet here. Main risks are silent off-by-one/overflow geometry bugs, capability-dependent branches that change queue layout, and many WARN-based “should never happen” invariants that protect hardware ABI assumptions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.h`
- Public declarations for the parameter engine: option structs (`mlx5e_xsk_param`, `mlx5e_rq_opt_param`), fully built CQ/RQ/SQ/channel parameter structs, and calculation/build helper prototypes.
- ABI-relevant notes live here too: callers depend on these structs containing firmware command buffers (`cqc`, `rqc`, `sqc`) and computed host metadata (`wq`, frag info, stop room). The inline helpers `mlx5e_params_print_info()` and `mlx5e_rqo_xsk_param()` are convenience wrappers around the larger sizing logic.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.c`
- Adds PCIe congestion event support backed by a general-object firmware resource. It creates/destroys/queries a `PCIE_CONG_EVENT` object, tracks last inbound/outbound congestion state, updates per-transition counters, and exposes them through an ethtool stats group.
- Configuration is sourced from devlink driverinit params (`*_IN_LOW/HIGH`, `*_OUT_LOW/HIGH`) and validated so low < high on each direction. Depends on EQ object-change notifications and firmware general-object commands. Risks: stale events are counted but otherwise ignored, init fails hard on invalid thresholds, and stats updates are single-threaded workqueue state transitions without extra locking.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.h`
- Declares init/cleanup for the PCIe congestion event feature.
- Integration note: unlike some other optional features, this header has no stub ifdefs; support gating happens in `mlx5e_pcie_cong_event_init()` via `mlx5_pcie_cong_event_supported()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.c`
- Assorted Ethernet port register helpers: query/set PTYS/autoneg, derive link speed, query/set PBMC/SBPR/SBCM/PPTB port buffer registers, and get/set FEC configuration via PPLM.
- The FEC portion is the most complex: it maps per-link-mode admin/capability fields across many speed families, remaps generic RS policy to speed-specific encodings, and applies only supported policies. Risks: register field coverage must stay aligned with firmware definitions, legacy-vs-extended PTYS fallback affects link speed reporting, and several helpers allocate temporary command buffers on each call.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.h`
- Declares the port-register and FEC APIs used elsewhere in `en`. It also defines the driver’s FEC policy enum values, which are software-visible encodings passed into the PPLM helpers.
- Study note: this header is the narrow contract for port-level knobs; actual register packing and capability branching all live in `port.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.c`
- Implements manual port buffer management for DCB/PFC use cases. It reads PBMC state into `struct mlx5e_port_buffer`, calculates xoff/xon thresholds from cable length, MTU, and link speed, updates shared buffer pool sizing (`SBPR`) and per-buffer pool assignment (`SBCM`), and optionally updates prio→buffer mapping.
- Key policy logic is `select_sbcm_params()` plus `update_buffer_lossy()`: a buffer becomes lossless if any mapped priority has PFC/global pause, and lossless buffers must stay large enough for threshold math. Risks: unit conversions between bytes and buffer cells, interdependence between headroom and shared pool capacity, and multiple mutable inputs (`PFC`, `prio2buffer`, `cable_len`, `size`) that can invalidate each other.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.h`
- Declares port-buffer structures, feature macro `MLX5_BUFFER_SUPPORTED()`, change-bit flags, and query/manual-config APIs. `MLX5E_MAX_NETWORK_BUFFER` is 8 visible traffic buffers; total hardware buffers tracked here are 10 including internal buffers.
- Integration role: provides the data model for user-facing DCB buffer tuning code; semantics such as `headroom_size` vs `spare_buffer_size` are defined by the implementation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.c`
- Builds the dedicated PTP channel: optional RX RQ plus per-TC TX SQs and separate timestamp CQ. It also manages RX flow steering for L2/UDP PTP, NAPI polling, metadata tracking for TX port-timestamp CQEs, and recovery when CQE/port timestamps diverge too much or become unhealthy.
- Important structures are `mlx5e_ptp_fs`, `mlx5e_ptp_params`, metadata freelist/map, and the pending-port-CQE tracker list. Dependencies span queue builders from `params.c`, flow steering redirect helpers, timestamp translators, health reporter hooks, and netdev/NAPI APIs. Risks: complex dual-timestamp matching, metadata-capacity coupling to SQ size and capability `ts_cqe_metadata_size2wqe_counter`, and recovery paths triggered by time-difference or undelivered-CQE heuristics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.h`
- Public PTP channel contract: main structs for metadata FIFO/map and `mlx5e_ptpsq`/`mlx5e_ptp`, lifecycle APIs, RX-FS management, and skb CB timestamp helpers.
- Inline helpers expose the hot-path conventions: which packets use PTP SQ (`mlx5e_use_ptpsq()`), how metadata IDs are queued/reused, and how skb control-buffer space is repurposed. Study note: CB layout assumptions are enforced with `BUILD_BUG_ON`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.c`
- Bridges HTB/MQPRIO policy to actual mlx5e QoS SQ lifecycle. It validates rates, maps QoS qids into netdev TX queue indices, allocates/open/activates/deactivates/closes per-channel QoS SQ arrays, resets qdiscs during queue moves, and dispatches TC HTB commands to `htb.c`.
- Also contains a simpler MQPRIO rate-limit tree helper (`mlx5e_mqprio_rl_*`) that creates one root and `num_tc` leaf nodes in firmware. Dependencies include `params.c` builders, `htb.h`, firmware QoS node APIs, RCU queue pointers, and net/sched APIs. Risks: TXQ↔SQ pointer publication barriers matter for datapath correctness, queue-count assumptions differ when PTP is enabled, and failures opening SQs are sometimes tolerated while leaving class state partially present.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.h`
- Declares QoS constants and APIs: byte-rate validation, max leaf count, SQ lifecycle helpers, TX datapath qid mapping, HTB setup, and MQPRIO rate-limit support.
- Integration note: this is the common surface used by HTB code, general `en` code, and any caller needing firmware QoS node IDs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bond.c`
- Supports bonding of mlx5 representors in eswitch offloads mode. It tracks per-LAG metadata (`metadata_reg_c_0`) and slave membership, programs ingress metadata on enslave, tears down ingress/egress/rx-rule state on unslave, and reacts to active-slave changes by repointing egress ACL forwarding and rebuilding the active RX rule.
- Integration is via netdevice notifier events (`CHANGEUPPER`, `CHANGELOWERSTATE`) and eswitch ACL helpers. Risks: all core operations assume `rtnl_lock`, metadata objects are shared across slaves of the same `lag_dev`, and mixed vendor/non-representor lower devices are explicitly unsupported.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.c`
- Integrates representors with Linux bridge/switchdev. It links/unlinks bridge ports (including peer/shared-FDB cases), handles bridge VLAN/MDB/attribute operations, processes FDB add/del events asynchronously via work items, and runs periodic `mlx5_esw_bridge_update()` maintenance on an ordered workqueue.
- Important helpers resolve representor/vport identity through LAG and lower-dev stacks, and distinguish local vs peer eswitch ownership. Dependencies include switchdev notifiers, eswitch bridge offload core (`esw/bridge.h`), RTNL, and shared-FDB LAG checks. Risks: many paths depend on precise notifier context and device topology, and asynchronous FDB work must retain copied MAC/dev references correctly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.h`
- Simple feature-gated bridge-offload interface. With `CONFIG_MLX5_BRIDGE`, real init/cleanup are declared; otherwise callers get no-op inlines.
- Integration note: this keeps bridge support optional without cluttering call sites.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.c`
- Maintains representor neighbor tracking for encapsulation offloads. It owns a rhashtable of `mlx5e_neigh_hash_entry`, a linked list for periodic stats/used-value walks, a netevent notifier for ARP/ND updates and delay-probe-time changes, and work items that reconcile neighbor validity/MAC changes into flow reoffload decisions.
- Core correctness points are refcounted RCU-protected neighbor entries, `encap_lock` for attach/detach/update coordination, and per-neighbor lists of dependent encap entries. Risks: work items snapshot neighbor state under `n->lock` then act later, minimum sampling interval is tuned dynamically from neighbor parameters, and cleanup relies on flushing the workqueue before destroying tables.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.h`
- Declares neighbor-tracking APIs for representor TC encap handling and feature-gates them behind `CONFIG_MLX5_CLS_ACT`.
- Study note: only init/cleanup get stubbed in the disabled case; the richer APIs are available only when TC offload support is compiled in.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c`
- Main TC offload glue for representors. It handles direct and indirect flower/matchall/FT/action offloads, neighbor/encap attachment, reoffload triggering, and RX metadata decoding (`mlx5e_rep_tc_receive`) that restores marks/CT/tunnel context before forwarding or GRO.
- Dependencies are broad: eswitch offload core, flow chains, CT, tunnel metadata, sampling, IPsec RX metadata, internal ports, neighbor tracking, and action modules. Important local structures include `mlx5e_rep_indr_block_priv` for indirect block binding. Risks: many topology-dependent support checks, separate ingress/egress/FT flag combinations, and RX metadata interpretation must stay aligned with hardware register packing (`reg_c0`, `reg_c1`, tunnel bits, zone bits).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.h`
- Public representor TC interface with `CONFIG_MLX5_CLS_ACT` gating. Exposes lifecycle hooks, netdevice event registration, flow update/encap attach APIs, TC setup, and the RX receive hook.
- In the disabled case it degrades cleanly to no-ops or generic GRO receive, which keeps non-offload builds simple while preserving call-site structure.
