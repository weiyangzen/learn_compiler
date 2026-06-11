## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_tx.c`
- Purpose: TX datapath for `mlx4_en`, covering SQ/ring lifetime, CQ completion handling, descriptor construction, BlueFlame/MMIO doorbells, SKB/XDP transmit, and cleanup/recycle paths.
- Important symbols/configuration: `mlx4_en_create_tx_ring`/`destroy`/`activate`/`deactivate`; `mlx4_en_process_tx_cq`; `mlx4_en_xmit`; `mlx4_en_xmit_frame`; `mlx4_en_free_tx_desc` vs `mlx4_en_recycle_tx_desc` via `INDIRECT_CALL_2`; `mlx4_en_is_tx_ring_full`; `MLX4_EN_PRIV_FLAGS_BLUEFLAME`; `HWTSTAMP_TX_ON`; `TX_XDP`; `HEADROOM`, `MLX4_MAX_DESC_TXBBS`, `LOG_TXBB_SIZE`, `TXBB_SIZE`.
- Dependencies: Linux net core (`sk_buff`, BQL helpers, NAPI, queue stop/wake APIs), DMA mapping APIs, page-pool APIs for XDP recycle, mlx4 core QP/CQ/HWQ allocators, and shared driver state in `mlx4_en.h`.
- Integration role: This is the fast path between Linux TX queues and mlx4 send queues. It translates SKBs into WQEs, tracks DMA mappings in `tx_info`, consumes CQEs, updates BQL, and triggers restart work on CQE errors.
- Risks: Heavy reliance on producer/consumer wrap logic and memory barriers (`dma_wmb`, `wmb`, `smp_rmb`) makes ordering bugs expensive. `get_real_size()` drops malformed/nonlinear TSO headers. Bounce-buffer handling is required when a WQE wraps the ring. The free/recycle indirect call means `tx_info` fields must be initialized consistently for normal SKB and XDP page-backed completions.
- Study notes: Follow one packet through `mlx4_en_xmit` -> `mlx4_en_tx_write_desc` -> `mlx4_en_process_tx_cq`. Pay attention to how inline vs DMA-mapped payloads change `data_offset`, `nr_maps`, and cleanup behavior, and how BlueFlame is disabled for wrapped or VLAN-tagged cases.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/eq.c`
- Purpose: Event Queue management for mlx4 core, including EQ allocation, interrupt delivery, async event dispatch, SR-IOV slave event forwarding, and MSI-X vector assignment.
- Important symbols/configuration: `get_async_ev_mask`; `eq_set_ci`; `get_eqe`/`next_eqe_sw`; `mlx4_eq_int`; `mlx4_create_eq`/`mlx4_free_eq`; `mlx4_init_eq_table`/`mlx4_cleanup_eq_table`; `mlx4_assign_eq`; `MLX4_NUM_ASYNC_EQE`, `MLX4_NUM_SPARE_EQE`, `MLX4_EQ_ENTRY_SIZE`; owner/state flag macros; `MLX4_EVENT_TYPE_*` switch handling.
- Dependencies: IRQ APIs, DMA coherent allocation, mlx4 command layer (`MAP_EQ`, `SW2HW_EQ`, `HW2SW_EQ`), bitmap/MTT helpers, CPU affinity and RFS acceleration hooks, and virtualization state from `mlx4_priv`.
- Integration role: Central interrupt/event demultiplexer for completions, errors, port state changes, command completions, comm-channel activity, FLR, and recoverable warnings. It also exposes EQ vector allocation utilities used by upper mlx4 users.
- Risks: The master/slave event forwarding logic rewrites ports and routes events by resource ownership; mistakes here affect SR-IOV isolation. Ownership-bit XOR logic and EQE stride handling are hardware-format-sensitive. Cleanup order matters: IRQ synchronization, tasklet disable, MTT teardown, and UAR unmap must stay aligned.
- Study notes: The big `mlx4_eq_int()` switch is the control-plane hub. For comprehension, separate it into completion events, resource-owner-forwarded events, port events, and virtualization-only events. The `set_and_calc_slave_port_state()` state machine is important for IB slave notification semantics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.c`
- Purpose: Firmware command marshalling and capability/configuration layer for mlx4, including device/port/function queries, HCA init/query/close, SR-IOV wrappers, register access, QoS exposure gating, and misc firmware utilities.
- Important symbols/configuration: `MLX4_GET`/`MLX4_PUT` endian-aware mailbox helpers; module param `enable_qos`; `mlx4_QUERY_DEV_CAP`, `QUERY_PORT`, `QUERY_FUNC`, `QUERY_FUNC_CAP`, `QUERY_FW`, `INIT_HCA`, `QUERY_HCA`, `INIT_PORT`, `CLOSE_PORT`, `CONFIG_DEV`, `ACCESS_REG`, `mlx4_opreq_action`; many hard-coded mailbox offsets define the firmware ABI surface.
- Dependencies: mlx4 command mailbox API, capability/state structs from `fw.h`, ICM iteration from `icm.h`, Linux ethernet helpers, and virtualization/resource-management state in `mlx4_priv`.
- Integration role: This is the primary bridge from driver logic to firmware ABI. It discovers hardware limits, programs HCA layout and steering mode, sanitizes capabilities exposed to guests, manages port lifecycle, configures VXLAN/RoCEv2/QoS-related knobs, and services required-op callbacks from firmware.
- Risks: Offset-based mailbox decoding is brittle and tightly coupled to FW revision. Many paths rewrite or suppress capabilities for VFs (`QUERY_*_wrapper` functions); mismatches here can break guest ABI or expose unsupported features. Endianness and bitfield composition are pervasive. `mlx4_opreq_action()` depends on firmware-driven control flow and steering mode constraints.
- Study notes: Read this file in layers: capability discovery (`QUERY_*`), initialization (`INIT_HCA`/`INIT_PORT`), virtualization wrappers, then misc config (`CONFIG_DEV`, `ACCESS_REG`, MAD demux). The VF wrappers are especially important because they deliberately mask features like BlueFlame, timestamping, RoCE, QCN, and rate limiting.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.h`
- Purpose: Shared firmware-facing type and API declarations for mlx4 core.
- Important symbols/configuration: `struct mlx4_port_cap`, `mlx4_dev_cap`, `mlx4_func_cap`, `mlx4_func`, `mlx4_adapter`, `mlx4_init_hca_param`, `mlx4_mod_stat_cfg`; prototypes for capability queries, firmware lifecycle, ICM mapping, and command helpers.
- Dependencies: Pulls in `mlx4.h` and `icm.h`; types here are consumed by `fw.c`, EQ setup, and broader mlx4 core code.
- Integration role: Defines the in-memory representation of firmware-discovered capabilities and the function contract between higher-level driver code and the firmware command layer.
- Risks: These structs are not raw FW mailboxes, but they directly encode interpreted capability semantics. Changes here propagate widely across core, netdev, and SR-IOV code. Array sizing such as `port_cap[MLX4_MAX_PORTS + 1]` assumes 1-based port indexing used throughout mlx4.
- Study notes: Use this header as a map when reading `fw.c`; most large query functions exist to populate these structures.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.c`
- Purpose: Firmware command wrappers for Enhanced QoS / ETS / per-VPort QoS features.
- Important symbols/configuration: `mlx4_SET_PORT_PRIO2TC`; `mlx4_SET_PORT_SCHEDULER`; `mlx4_ALLOCATE_VPP_get/set`; `mlx4_SET_VPORT_QOS_get/set`; mailbox layout structs `mlx4_set_port_prio2tc_context`, `mlx4_set_port_scheduler_context`, `mlx4_alloc_vpp_param`, `mlx4_set_vport_context`; opcode modifiers `MLX4_ALLOCATE_VPP_*` and `MLX4_SET_VPORT_QOS_*`.
- Dependencies: mlx4 command mailbox API, QoS constants and public API definitions from `fw_qos.h`, generic firmware helpers from `fw.h`.
- Integration role: Encapsulates the specific mailbox formats for traffic-class mapping, scheduler bandwidth/rate limits, VPP allocation per user priority, and granular QoS per VF/VPort.
- Risks: The scheduler uses unit conversion between 100 Mbps and 1 Gbps rate-limit units; callers must pass arrays sized to `MLX4_NUM_TC`/`MLX4_NUM_UP`. The VPort QoS enable bit handling is non-obvious: `set` writes `enable << 31`, while `get` checks low bits of the returned field, so reviewers should verify this matches firmware semantics rather than assuming a symmetric format.
- Study notes: This file is thin but ABI-sensitive. It is best read alongside `fw_qos.h` comments because most policy constraints live in the documented call contracts rather than in code-side validation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.h`
- Purpose: Public declarations and API documentation for mlx4 QoS firmware operations.
- Important symbols/configuration: `MLX4_NUM_UP`, `MLX4_NUM_TC`, `MLX4_DEFAULT_QOS_PRIO`, `MLX4_VPP_DEFAULT_VPORT`, `struct mlx4_vport_qos_param`, and the exported QoS command prototypes.
- Dependencies: Includes mlx4 command/device headers and is implemented by `fw_qos.c`.
- Integration role: Serves as the public contract for mlx4 QoS consumers. The block comments capture operational preconditions such as “port type must be set”, “no QPs open”, and array semantics per traffic class or priority.
- Risks: Very little validation is visible in the implementation, so these comments are effectively part of the ABI contract. Mis-sized arrays or invalid sequencing are caller hazards.
- Study notes: The comments are high-value here; they explain firmware expectations that the code mostly assumes rather than enforces.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.c`
- Purpose: Internal Context Memory allocator and table manager for mlx4 firmware-owned object spaces.
- Important symbols/configuration: `MLX4_ICM_ALLOC_SIZE`, `MLX4_TABLE_CHUNK_SIZE`; `mlx4_alloc_icm`/`free_icm`; `mlx4_MAP_ICM`, `UNMAP_ICM`, `MAP_ICM_AUX`; `mlx4_table_get`/`put`/`find`; `mlx4_init_icm_table`/`cleanup_icm_table`.
- Dependencies: page allocator, scatterlist/DMA mapping APIs, mlx4 firmware map/unmap commands via `fw.c`, and data structures from `icm.h`.
- Integration role: Provides the backing memory and lazy chunk mapping for firmware tables such as QP/CQ/EQ/MTT-like regions. It is part allocator, part virtual-memory manager for device-visible ICM space.
- Risks: High-order allocation fallback logic is performance-sensitive and can fail under memory pressure. Non-coherent chunks depend on `dma_map_sg` and chunk-local `nsg` accounting. `mlx4_table_find()` intentionally only supports lowmem mappings; it returns `NULL` for highmem-backed tables. Refcounts are simple integers protected by a mutex, so all users must respect that locking model.
- Study notes: The key pattern is “allocate/mmap one 256 KB table chunk on first use, increment refcount per object range, unmap/free when refcount drops to zero.” Reserved firmware objects are pinned by incrementing the initial chunk refcount during table init.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.h`
- Purpose: Type definitions and inline iterators for mlx4 ICM chunks/tables.
- Important symbols/configuration: `MLX4_ICM_CHUNK_LEN`, `MLX4_ICM_PAGE_SHIFT`, `MLX4_ICM_PAGE_SIZE`; `struct mlx4_icm_buf`, `mlx4_icm_chunk`, `mlx4_icm`, `mlx4_icm_iter`; iterator helpers `mlx4_icm_first/last/next`, `mlx4_icm_addr`, `mlx4_icm_size`; table API declarations.
- Dependencies: Linux list/mutex/PCI headers and `struct mlx4_icm_table`/`mlx4_dev` definitions from broader mlx4 headers.
- Integration role: This header formalizes how the firmware mapping layer walks chunked DMA memory, abstracting coherent buffers and SG-backed pages behind a shared iterator.
- Risks: Iterator semantics depend on `chunk->nsg` meaning “DMA-mapped segments/pages actually available”; misuse before mapping would break traversal. The union between `sg[]` and `buf[]` makes the `coherent` flag semantically critical.
- Study notes: `mlx4_map_cmd()` in `fw.c` uses these iterators directly, so understanding `mlx4_icm_addr()` and `mlx4_icm_size()` is enough to follow firmware mapping command construction.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/intf.c`
- Purpose: Driver-interface registration layer for mlx4, handling auxiliary devices (`eth`/`ib`), event notifier chains, bonding-triggered rebinds, and device up/down registration.
- Important symbols/configuration: global `intf_mutex`; `mlx4_adev_init`/`cleanup`; `add_adev`/`del_adev`; `mlx4_register_auxiliary_driver`; `mlx4_do_bond`; `mlx4_register_device`/`unregister_device`; `mlx4_dispatch_event`; support probes `is_eth_supported`/`is_ib_supported`.
- Dependencies: Linux auxiliary bus, notifier chains, devlink, and mlx4 core state including `persist->interface_state`, bonding flags, and catastrophic polling helpers.
- Integration role: Converts one mlx4 PCI/core device into protocol-specific auxiliary children, lets consumers register for device events, and restarts relevant children when bonding mode changes.
- Risks: Hotplug/rebind behavior is serialized by a single global mutex; callers must respect interface-state transitions. Bonding support is gated by `MLX4_DEV_CAP_FLAG2_PORT_REMAP` and explicitly disabled for SR-IOV paths. Auxiliary device recreation drops and rebuilds protocol-facing devices, so state must be reconstructible by child drivers.
- Study notes: The file is small but important architecturally: mlx4 core is not itself the protocol device. The `rescan_drivers_locked()` path shows the lifecycle model clearly: remove unsupported children, add supported ones, and tie that to `MLX4_INTERFACE_STATE_UP`.
