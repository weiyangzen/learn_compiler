## `sources/bpf-next/drivers/infiniband/hw/irdma/ws.c`
- Purpose: manages the iRDMA work-scheduler tree per VSI and traffic class, creating a root -> VSI -> TC hierarchy in software and mirroring it to firmware via CQP commands.
- Key symbols/deps: `irdma_ws_add/remove/reset`, `irdma_alloc_node/free_node`, `irdma_ws_cqp_cmd`, `ws_find_node`, `irdma_tc_in_use`; depends on `struct irdma_sc_vsi`, per-UP QoS state, device-global `ws_mutex`, node-ID allocators, and `register_qset/unregister_qset` callbacks into LAN scheduling.
- Risks/study notes: root nodes intentionally use index `0` while children allocate IDs; error unwinding is careful but layered; `irdma_tc_in_use()` only locks `qos[user_pri].qos_mutex` while scanning other UP `qplist`s, so cross-UP emptiness checks rely on external serialization assumptions.

## `sources/bpf-next/drivers/infiniband/hw/irdma/ws.h`
- Purpose: defines the minimal ABI for the iRDMA scheduler tree.
- Key symbols/deps: `enum irdma_ws_node_type`, `enum irdma_ws_match_type`, and `struct irdma_ws_node` carrying list links, parent pointer, firmware/LAN identifiers, traffic-class metadata, and bitfields `type_leaf`/`enable`.
- Risks/study notes: `abstraction_layer` and `l2_sched_node_id` exist here but are not manipulated in the visible `ws.c`; this header is the map for understanding which fields are software-only vs firmware/LAN-facing.

## `sources/bpf-next/drivers/infiniband/hw/mana/Kconfig`
- Purpose: adds the MANA RDMA driver build option.
- Key symbols/deps: `CONFIG_MANA_INFINIBAND` is `tristate`; depends on `NETDEVICES`, `ETHERNET`, `PCI`, and `MICROSOFT_MANA`.
- Risks/study notes: this driver is explicitly coupled to the Ethernet/MANA stack rather than being standalone RDMA-only hardware support.

## `sources/bpf-next/drivers/infiniband/hw/mana/Makefile`
- Purpose: defines the MANA RDMA object composition.
- Key symbols/deps: builds `mana_ib.o` from `device.o main.o wq.o qp.o cq.o mr.o ah.o wr.o counters.o`.
- Risks/study notes: file list matches the code split: device/registration, low-level GDMA helpers, queue-pair lifecycle, CQ/WQ/WR handling, AH, MR/DM, and stats.

## `sources/bpf-next/drivers/infiniband/hw/mana/ah.c`
- Purpose: creates and destroys address handles for RoCE UD traffic by preparing a DMA-backed AV buffer.
- Key symbols/deps: `mana_ib_create_ah`, `mana_ib_destroy_ah`, `struct mana_ib_ah`, `struct mana_ib_av`; depends on `rdma_ah_*` helpers, GID network type detection, and `mdev->av_pool`.
- Risks/study notes: only kernel-created RoCE+GRH AHs are accepted (`udata` rejected); firmware format wants fields byte-reversed via `copy_in_reverse`; IPv4 handling is asymmetric because `dest_ip` gets `::ffff:` prefix bytes but `src_ip` only copies the last 4 bytes.

## `sources/bpf-next/drivers/infiniband/hw/mana/counters.c`
- Purpose: exposes hardware stats descriptors and GDMA-backed query paths for device-level and port/VF-level counters.
- Key symbols/deps: descriptor tables `mana_ib_port_stats_desc` / `mana_ib_device_stats_desc`, allocators `mana_ib_alloc_hw_*_stats`, fetchers `mana_ib_get_hw_*_stats`; depends on `mana_gd_send_request` and the command/response structs in `mana_ib.h`.
- Risks/study notes: `mana_ib_get_hw_stats()` ignores the `index` argument and dispatches solely on `port_num == 0`; counter ordering must stay locked to the enums in `counters.h` or userspace stats names/value indices drift.

## `sources/bpf-next/drivers/infiniband/hw/mana/counters.h`
- Purpose: declares the counter enums and the RDMA stats entry points.
- Key symbols/deps: `enum mana_ib_port_counters`, `enum mana_ib_device_counters`, and prototypes for allocation/fetch functions.
- Risks/study notes: enum order is ABI-relevant to `stats->value[]` population in `counters.c`; changing it would silently remap statistics names.

## `sources/bpf-next/drivers/infiniband/hw/mana/cq.c`
- Purpose: handles CQ creation/destruction, callback installation, kernel polling, and the software shadow-completion path used for kernel UD/GSI traffic.
- Key symbols/deps: `mana_ib_create_cq/destroy_cq`, `mana_ib_install_cq_cb/remove_cq_cb`, `mana_ib_poll_cq`, `mana_drain_gsi_sqs`, shadow-queue helpers, `mana_gd_poll_cq`; depends on `gdma_context->cq_table` and queue ownership conventions from `main.c`/`qp.c`.
- Risks/study notes: user/kernel and RNIC/raw modes diverge sharply; polling only turns hardware CQEs into software completions for QPs handled by `mana_handle_cqe()` (visible UD/GSI path), so understanding RC/raw completion behavior requires following which queues are polled by kernel vs userspace.

## `sources/bpf-next/drivers/infiniband/hw/mana/device.c`
- Purpose: is the MANA RDMA driver entrypoint, wiring IB ops, probing auxiliary devices, creating RNIC/Ethernet mode instances, and registering/unregistering with RDMA core.
- Key symbols/deps: `mana_ib_dev_ops`, optional stats/DM op tables, `mana_ib_probe/remove`, `mana_ib_netdev_event`; depends on auxiliary bus, netdevice association, EQ/RNIC adapter setup, MAC programming, and `dma_pool_create`.
- Risks/study notes: probe has multi-stage rollback with RNIC-vs-ETH branches; MACs added during multi-port RNIC setup are not visibly removed on partial failure in this file; notifier path only handles `NETDEV_CHANGEUPPER`.

## `sources/bpf-next/drivers/infiniband/hw/mana/main.c`
- Purpose: provides most low-level resource management: PDs, ucontexts, doorbell pages, DMA regions, queues, mmap, EQs, adapter caps, and many device/query helpers.
- Key symbols/deps: `mana_ib_alloc/dealloc_pd`, `mana_ib_alloc/dealloc_ucontext`, `mana_ib_create/destroy_queue`, `mana_ib_gd_create_dma_region`, `mana_ib_query_*`, `mana_ib_create/destroy_eqs`, `mana_ib_gd_create/destroy_rnic_adapter`; depends heavily on GDMA request/response protocols and `ib_umem` iteration helpers.
- Risks/study notes: DMA-region creation is chunked across a first `CREATE_DMA_REGION` plus repeated `ADD_PAGES` messages, so ownership/error cleanup is subtle; several values are hard-coded or stubbed in this revision (`query_gid()` returns success without filling data, `query_port()` reports fixed width/speed semantics).

## `sources/bpf-next/drivers/infiniband/hw/mana/mana_ib.h`
- Purpose: central internal header for the MANA RDMA driver, defining software objects, firmware command IDs, and hardware request/response layouts.
- Key symbols/deps: `struct mana_ib_dev/pd/cq/qp/wq/mr/dm/ah`, queue-type enums, command codes like `MANA_IB_CREATE_RC_QP`, CQE/WQE structs, helper inlines `mdev_to_gc`, `mana_get_qp_ref`, `mana_ib_is_rnic`, `copy_in_reverse`.
- Risks/study notes: this file is effectively the driver ABI to GDMA/RNIC firmware; queue-ID lookup uses `MANA_SENDQ_MASK` to disambiguate SQ/RQ IDs, which is critical to completion dispatch; endianness reversal is pervasive and easy to misuse.

## `sources/bpf-next/drivers/infiniband/hw/mana/mr.c`
- Purpose: implements memory registration, DMA MRs, memory windows, device memory allocation, and DM-backed MRs.
- Key symbols/deps: `mana_ib_reg_user_mr`, `mana_ib_reg_user_mr_dmabuf`, `mana_ib_get_dma_mr`, `mana_ib_alloc/dealloc_mw`, `mana_ib_alloc/dealloc_dm`, `mana_ib_reg_dm_mr`, plus `mana_ib_verbs_to_gdma_access_flags` and `mana_ib_gd_create/destroy_mr`.
- Risks/study notes: the driver creates a DMA region first and then wraps it in a GDMA MR, after which ownership is assumed to move into firmware; invalid-flag handling is inconsistent across entry points (`-EINVAL` vs `-EOPNOTSUPP`), so callers must not assume uniform failure modes.

## `sources/bpf-next/drivers/infiniband/hw/mana/qp.c`
- Purpose: creates, modifies, destroys, and indexes raw/RSS/RC/UD/GSI QPs, including RSS vPort steering and CQ linkage for kernel UD/GSI polling.
- Key symbols/deps: `mana_ib_create_qp`, `mana_ib_modify_qp`, `mana_ib_destroy_qp`, helpers for raw/RSS/RC/UD creation, QP-table helpers `mana_table_store/remove_qp`, and `mana_ib_cfg_vport_steering`; depends on `mana_create_wq_obj`, GDMA RNIC QP creation, shadow queues, and CQ callback registration.
- Risks/study notes: user UD QPs are explicitly unsupported; RSS teardown contains a prominent best-effort warning that disabling vPort RX may fail, leaving possible bogus completions if CQ IDs are later reused; studying ownership transfers of `gdma_region` is key because raw/RSS/RNIC object creation consumes them.

## `sources/bpf-next/drivers/infiniband/hw/mana/shadow_queue.h`
- Purpose: provides a tiny ring-buffer abstraction used to remember posted kernel UD/GSI WQEs until hardware completions arrive.
- Key symbols/deps: `struct shadow_queue`, `shadow_queue_*` accessors, `struct shadow_wqe_header`, and UD send/recv shadow entry types.
- Risks/study notes: helpers do no locking and assume caller serialization; `create_shadow_queue()` allocates memory and sets `length/stride` but does not explicitly zero indices, so correctness depends on the containing object being zero-initialized before first use.

## `sources/bpf-next/drivers/infiniband/hw/mana/wq.c`
- Purpose: implements WQ objects used mainly by raw-packet RSS receive flows.
- Key symbols/deps: `mana_ib_create_wq`, `mana_ib_modify_wq`, `mana_ib_destroy_wq`, `mana_ib_create/destroy_rwq_ind_table`; depends on userspace-provided queue memory and `mana_ib_create_queue`.
- Risks/study notes: `modify_wq()` is entirely unsupported; indirection-table create/destroy are deliberate no-ops because state is consumed later during RSS QP creation rather than stored here.

## `sources/bpf-next/drivers/infiniband/hw/mana/wr.c`
- Purpose: posts kernel UD/GSI send and receive work requests into GDMA queues and mirrors them into shadow queues for later CQ polling.
- Key symbols/deps: `mana_ib_post_recv`, `mana_ib_post_send`, `mana_ib_post_recv_ud`, `mana_ib_post_send_ud`, `struct rdma_send_oob`; depends on `mana_gd_post_work_request`, `mana_gd_wq_ring_doorbell`, `mana_ib_ah`, and shadow-queue helpers.
- Risks/study notes: only UD/GSI and `IB_WR_SEND` are supported; max SGE count is hard-limited to `2`; `mana_ib_post_send()` declares `int err;` without initialization, so an empty WR list would return an indeterminate value.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/Kconfig`
- Purpose: adds the mlx4 InfiniBand driver build option.
- Key symbols/deps: `CONFIG_MLX4_INFINIBAND` depends on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`; selects `NET_VENDOR_MELLANOX` and `MLX4_CORE`.
- Risks/study notes: the select/dependency pattern shows this driver is layered on the mlx4 core and expects IP networking support.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/Makefile`
- Purpose: defines the mlx4 InfiniBand link unit.
- Key symbols/deps: builds `mlx4_ib.o` from AH/CQ/doorbell/MAD/main/MR/QP/SRQ/MCG/CM/alias_GUID/sysfs pieces.
- Risks/study notes: the source list highlights the driver’s breadth: standard verbs resources plus CM virtualization and SR-IOV alias GUID management.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/ah.c`
- Purpose: creates/querys mlx4 address vectors for native InfiniBand and RoCE, including special slave-mode setup.
- Key symbols/deps: `create_ib_ah`, `create_iboe_ah`, `mlx4_ib_create_ah`, `mlx4_ib_create_ah_slave`, `mlx4_ib_query_ah`; depends on RDMA AH helpers, GID/L2 lookup helpers, and mlx4 capability bits for supported rates.
- Risks/study notes: RoCE requires GRH and may need L2-field lookup that can fail; static-rate selection walks downward until hardware supports the requested rate, so requested and programmed rates may differ.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/alias_GUID.c`
- Purpose: manages SR-IOV alias GUID state via SA `GUIDInfo` records, caching, retry/backoff, slave notifications, and per-port workqueues.
- Key symbols/deps: `mlx4_ib_update_cache_on_guid_change`, `mlx4_ib_slave_alias_guid_event`, `aliasguid_query_handler`, `invalidate_guid_record`, `set_guid_rec`, `alias_guid_work`, init/destroy service functions; depends on `ib_sa`, mlx4 SR-IOV admin GUID storage, and multiple spinlock/workqueue domains.
- Risks/study notes: concurrency is the hard part here: async SA callbacks, delayed work, `going_down` state, and shared record bitmasks all interact; the main study path is `invalidate_guid_record -> alias_guid_work -> set_guid_rec -> aliasguid_query_handler -> notify/update cache`.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/cm.c`
- Purpose: virtualizes CM message IDs for SR-IOV, translating between slave-visible CM IDs and physical/host IDs and cleaning mappings after disconnect/reject timeouts.
- Key symbols/deps: RB-tree/xarray-backed `id_map_entry`, `rej_tmout_entry`, `mlx4_ib_multiplex_cm_handler`, `mlx4_ib_demux_cm_handler`, `mlx4_ib_cm_paravirt_init/clean`; depends on CM MAD layouts, workqueue-driven timeout cleanup, and GID-to-slave resolution.
- Risks/study notes: CM attribute-specific ID extraction is fragile because SIDR and non-SIDR messages use different fields; lifecycle relies on delayed cleanup after DREQ/REJ, so stale mappings and timeout races are the primary things to trace.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/cq.c`
- Purpose: implements mlx4 CQ allocation, user/kernel setup, resize, polling, error decoding, software flush completions, arming, and cleanup.
- Key symbols/deps: `mlx4_ib_create_cq`, `mlx4_ib_create_user_cq`, `mlx4_ib_resize_cq`, `mlx4_ib_poll_cq`, `mlx4_ib_poll_one`, `mlx4_ib_handle_error_cqe`, `mlx4_ib_cq_clean`; depends on mlx4 CQ/MTT/buffer APIs, doorbells, and QP/SRQ lookup.
- Risks/study notes: owner-bit handling and resize sentinel CQEs are central to correctness; the poll path mixes transport-specific completion decoding, proxy/tunnel receive handling, and software-generated flush completions on internal-error state, so this file is the core completion semantics implementation.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/doorbell.c`
- Purpose: manages user doorbell page pinning/mapping and reuse within an mlx4 ucontext.
- Key symbols/deps: `mlx4_ib_db_map_user`, `mlx4_ib_db_unmap_user`, and `struct mlx4_ib_user_db_page`; depends on `ib_umem_get`, SG DMA address extraction, and a per-ucontext list protected by `db_page_mutex`.
- Risks/study notes: mapping is page-granular and refcounted by aligned virtual page; the code assumes a valid single-page DMA address from the first SGL entry, so the contract with `ib_umem_get()` matters for correctness.
