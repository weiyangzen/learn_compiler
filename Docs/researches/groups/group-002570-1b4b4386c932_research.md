## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pagealloc.c`
Purpose: firmware page supply/reclaim manager for mlx5. It owns host page allocation, DMA mapping, per-function tracking, firmware `MANAGE_PAGES`/`QUERY_PAGES` commands, and async EQ-driven page requests.

Important symbols/configuration: `mlx5_pages_req` carries EQ requests into `pages_work_handler`; `fw_page` tracks one system page split into `MLX5_ADAPTER_PAGE_SIZE` chunks via `bitmask/free_count`; pages are indexed per function in `dev->priv.page_root_xa`; `MAX_RECLAIM_NPAGES` caps FW reclaim bursts to 50000 pages.

Dependencies/integration: uses mlx5 command interface (`mlx5_cmd_*`), EQ notifier registration, xarray/rbtree/list bookkeeping, DMA APIs, per-device counters (`page_counters`, `fw_pages`), debugfs hooks, and timeout helper `mlx5_tout_ms()`.

Risks: correctness depends on external serialization around `dev->priv.free_list` and `page_root_xa`; `release_all_pages()` force-frees all tracked chunks regardless of FW state; reclaim has a special `-ENXIO` path that synthesizes returned pages when FW is gone; `alloc_system_page()` retries DMA mappings if bus address 0 appears because FW forbids physical address 0.

Study notes: startup path is `mlx5_satisfy_startup_pages()` then later `mlx5_reclaim_startup_pages()`; runtime requests arrive via `req_pages_handler()` EQ events and are deferred to a singlethread workqueue; page ownership is tracked per function type (`SELF/HOST_PF/VF/EC_VF/SF`) so SR-IOV teardown can wait on outstanding pages.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.c`
Purpose: MSI-X/IRQ pool manager for PF/VF/SF devices. It allocates vectors, names them, attaches notifier chains, handles affinity/rmap integration, and builds per-device IRQ pools.

Important symbols/configuration: `struct mlx5_irq` wraps one virq plus refcount/notifier/cpumask; `struct mlx5_irq_pool` is the allocation domain; constants partition vectors between PF completion/control and SF control/completion pools; dynamic MSI-X support changes behavior substantially (`pci_msix_can_alloc_dyn()`).

Dependencies/integration: ties into PCI MSI-X APIs, `mlx5_irq_affinity_*`, EQ rmap support, SF awareness (`mlx5_core_is_sf()`), vport capability commands for dynamic VF MSI-X sizing, and parent/child IRQ-table sharing for SFs.

Risks: shutdown paths intentionally separate “free system IRQ resources” from “destroy mlx5 IRQ objects”, so callers must pick the right API; refcounting is mutex-protected but misbalanced `attach/detach` would leak or prematurely free virqs; pool sizing depends on CPU count, EQ caps, PCI limits, and SF counts, so vector exhaustion is expected in some configs.

Study notes: control IRQ allocation is special-cased to vector 0 for PF/VF pools; `mlx5_irq_request_vector()` adds completion offset unless only one IRQ exists; `mlx5_irq_table_create()` first allocates PCI vectors, then slices them into pools, with fallback to PF pools if SF-specific pools are absent.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.h`
Purpose: local IRQ-pool declarations and small helpers shared by PCI IRQ implementation.

Important symbols/configuration: naming limits (`MLX5_MAX_IRQ_NAME`, formatted name macro), `MLX5_EQ_REFS_PER_IRQ` refcount scaling, `struct mlx5_irq_pool` fields for xarray allocation range, thresholds, and per-CPU accounting.

Dependencies/integration: consumed by `pci_irq.c` and likely affinity/load-balancing code via opaque `struct mlx5_irq`.

Risks: `mlx5_irq_pool_is_sf_pool()` infers pool type from name prefix, so naming conventions are part of behavior.

Study notes: header exports only low-level allocation/refcount helpers; most policy remains in `pci_irq.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pd.c`
Purpose: tiny wrapper around firmware commands to allocate/deallocate protection domains.

Important symbols/configuration: `mlx5_core_alloc_pd()` issues `MLX5_CMD_OP_ALLOC_PD` and returns `pdn`; `mlx5_core_dealloc_pd()` issues `MLX5_CMD_OP_DEALLOC_PD`.

Dependencies/integration: direct mlx5 command mailbox macros only.

Risks: no local lifetime tracking; callers must pair alloc/dealloc correctly.

Study notes: exported symbols suggest cross-subsystem use, likely by RDMA, flow steering, or memory registration paths.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/port.c`
Purpose: broad port/register access layer for mlx5 NIC/IB features. It centralizes `ACCESS_REG` transactions and exposes helpers for link state, MTU, module EEPROM, DCB/PFC/ETS, WoL, trust state, DSCP mapping, and link-mode translation.

Important symbols/configuration: `mlx5_access_reg()` is the generic mailbox wrapper; many helpers build typed register payloads with `MLX5_SET/GET`; large static tables `mlx5e_link_info` and `mlx5e_ext_link_info` map PTYS bits to speed/lane metadata; `mlx5_ptys_ext_supported()` chooses legacy vs extended Ethernet link modes.

Dependencies/integration: depends heavily on firmware register schema macros from `linux/mlx5/driver.h`, capability bits (`MLX5_CAP_*`), and exported symbols for upper network/ethtool/devlink layers.

Risks: a visible bug exists in `mlx5_query_mtppse()` because it reads `event_arm` and `event_generation_mode` from `in` instead of `out`, so returned values appear wrong after a successful query; many setters assume local port 1; EEPROM reads intentionally clamp cross-page reads and depend on module-ID-specific paging rules.

Study notes: this file mixes control-plane register programming with pure translation helpers; `mlx5_port_ptys2info()` and `mlx5_port_info2linkmodes()` are the key bridge from raw FW protocol bits to Linux-visible link speed/mode concepts.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.c`
Purpose: QoS scheduling-tree helpers for NIC hierarchy.

Important symbols/configuration: `mlx5_qos_is_supported()` gates on four QoS capabilities; node creation helpers distinguish leaf queue groups vs inner TSAR DWRR nodes; root creation uses hardcoded `MLX5_QOS_DEFAULT_DWRR_UID`.

Dependencies/integration: built on generic scheduling-element command helpers from `rl.c` and capability checks/macros.

Risks: capability validation is minimal but present; hierarchy/type assumptions are fixed to NIC scheduling and DWRR.

Study notes: this is a thin policy layer over firmware scheduling elements, not a full scheduler manager.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.h`
Purpose: QoS public declarations and debug logging wrappers.

Important symbols/configuration: `MLX5_DEBUG_QOS_MASK`, `qos_err/warn/dbg` macros, prototypes for QoS node create/update/destroy helpers.

Dependencies/integration: includes `mlx5_core.h`, exposing this API to the rest of mlx5 core.

Risks: none beyond API surface.

Study notes: header scope is intentionally small; scheduling command primitives live elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.c`
Purpose: enables/disables RoCE exposure for mlx5 in eswitch contexts by programming a minimal RDMA RX flow table and default GID.

Important symbols/configuration: `mlx5_rdma_enable_roce_steering()` creates a 1-entry RDMA RX flow table/group and an allow rule pinned to manager vport traffic; `mlx5_rdma_make_default_gid()` synthesizes a link-local IPv6 GID from the NIC MAC; enable/disable sequences pair NIC vport RoCE state with GID programming and steering setup.

Dependencies/integration: depends on eswitch helpers, flow-table APIs, `mlx5_core_roce_gid_set()`, NIC vport RoCE enable/disable calls, and RDMA namespaces.

Risks: cleanup ordering matters; enable path carefully unwinds on later failure; feature is gated on `MLX5_CAP_GEN(dev, roce)` and RDMA flow-table capabilities.

Study notes: this code is not generic RDMA bring-up; it specifically handles RoCE plumbing inside mlx5 core when eswitch support is compiled in.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.h`
Purpose: small feature gate for the RoCE helpers.

Important symbols/configuration: when `CONFIG_MLX5_ESWITCH` is disabled, the API compiles to no-op inline stubs.

Dependencies/integration: used by callers that want unconditional buildability.

Risks: behavior differs entirely by Kconfig.

Study notes: typical mlx5 pattern for optional subsystem hooks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rl.c`
Purpose: packet-pacing/rate-limit table management plus generic scheduling-element command wrappers and QoS capability decoding.

Important symbols/configuration: `mlx5_qos_tsar_type_supported()` and `mlx5_qos_element_type_supported()` decode capability bitmasks; `mlx5_create/modify/destroy_scheduling_element_cmd()` wrap firmware scheduling commands; `mlx5_rl_table` usage is lazy/refcounted, storing deduplicated or dedicated rate-limit entries keyed by raw command payload plus UID.

Dependencies/integration: used by QoS code and any feature needing packet pacing; relies on device QoS capabilities, command mailboxes, and `dev->priv.rl_table`.

Risks: dedup semantics depend on raw payload equality and UID; `mlx5_rl_remove_rate_raw()` indexes directly with `index - 1` and assumes caller passes a valid nonzero hardware index; teardown force-clears any configured remaining rates.

Study notes: shared rates reuse a table slot by refcount; dedicated rates always consume a fresh slot; unlimited rate is reserved at hardware index 0 and never stored in the table.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/cmd.c`
Purpose: firmware command wrappers for scalable function lifecycle.

Important symbols/configuration: `mlx5_cmd_alloc_sf()/dealloc_sf()` issue `ALLOC_SF` and `DEALLOC_SF`; `mlx5_cmd_sf_enable_hca()/disable_hca()` toggle SF HCA state.

Dependencies/integration: used by SF hardware table and devlink SF management.

Risks: `mlx5_cmd_sf_disable_hca()` uses `MLX5_SET(enable_hca_in, in, embedded_cpu_function, 0)` instead of the matching `disable_hca_in` accessor; this may be harmless if field layouts are identical, but it is visibly inconsistent and worth checking against IFC definitions.

Study notes: intentionally minimal; higher-level state handling lives in SF table/devlink/vhca code.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.c`
Purpose: discovers and materializes active SFs as Linux auxiliary devices, driven by VHCA state events and optional active-state scans.

Important symbols/configuration: `mlx5_sf_dev_table` holds xarray of live aux devices plus BAR addressing metadata; `mlx5_sf_dev_add()` instantiates `struct mlx5_sf_dev`, computes BAR window from `base_address + sf_index * sf_bar_length`, and registers the auxiliary device; notifier `mlx5_sf_dev_state_change_handler()` reacts to VHCA state transitions.

Dependencies/integration: uses VHCA event subsystem, auxiliary bus, PCI BAR 2 layout, SF capability sizing, and tracepoints from `diag/dev_tracepoint.h`.

Risks: there is acknowledged race between “active query says active” and remote inactivation; code accepts transient probe/remove churn; destruction relies on notifier quiescence plus workqueue shutdown to avoid device add/remove races.

Study notes: for externally generated SFs, `mlx5_sf_dev_create_active_works()` creates a dedicated workqueue to query all possible functions and enqueue probe work for already-active ones.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.h`
Purpose: public SF auxiliary-device declarations and compile-time stubs.

Important symbols/configuration: `struct mlx5_sf_dev` stores auxiliary device wrapper, parent/child mdev pointers, BAR base, `sfnum`, and function ID; exported create/destroy/notifier APIs are no-ops when `CONFIG_MLX5_SF` is off.

Dependencies/integration: included by SF device driver, tracepoints, and SF devlink code.

Risks: none beyond config-dependent API disappearance.

Study notes: this header defines the object the auxiliary bus passes into the SF probe/remove driver.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/diag/dev_tracepoint.h`
Purpose: tracepoint definitions for SF auxiliary device add/remove lifecycle.

Important symbols/configuration: event class `mlx5_sf_dev_template` captures parent device name, `mlx5_sf_dev *`, aux ID, hardware function ID, and user-visible `sfnum`; concrete events are `mlx5_sf_dev_add` and `mlx5_sf_dev_del`.

Dependencies/integration: included with `CREATE_TRACE_POINTS` in `sf/dev/dev.c`.

Risks: tracepoints expose raw pointer values (`sfdev=%p`) for correlation.

Study notes: useful for reconstructing probe/remove ordering across asynchronous VHCA events.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/driver.c`
Purpose: auxiliary driver that probes each discovered SF as its own `mlx5_core_dev`.

Important symbols/configuration: probe allocates a devlink instance, wires child `mlx5_core_dev` fields (`pdev`, BAR address, parent mdev, adev index), runs `mlx5_mdev_init()`, `ioremap()`s the SF interface segment, connects peer devlink, and then calls either `mlx5_init_one_light()` or full `mlx5_init_one()`; remove/shutdown unwind health, unload, and devlink resources.

Dependencies/integration: auxiliary bus, devlink, eswitch-manager detection, core init/uninit entry points, and peer-devlink notifier plumbing.

Risks: probe/remove ordering is sensitive because peer devlink is set before the child devlink is registered; shutdown only unloads and breaks FW waits, while full remove also unmaps/uninitializes.

Study notes: “local SFs do light probe” is the key policy split: SFs under the local eswitch manager avoid full heavyweight bring-up.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/devlink.c`
Purpose: devlink-facing scalable function manager. It creates/deletes SF devlink ports, maps user attributes to hardware SF IDs, manages function activation/deactivation, and tracks hardware state transitions.

Important symbols/configuration: `struct mlx5_sf` is the per-port state object; `mlx5_sf_table` stores function-ID lookup xarray plus `sf_state_lock`; `mlx5_devlink_sf_port_new/del` implement port lifecycle; `mlx5_devlink_sf_port_fn_state_get/set` map devlink function state to VHCA state; notifier handlers update state on VHCA and eswitch mode changes.

Dependencies/integration: requires eswitch manager mode, switchdev mode, SF hardware table support, VHCA events, devlink-port/vport helpers, and SF HCA command wrappers.

Risks: deletion path has subtle deferred-free behavior because a disabled SF may still be attached remotely; state machine only accepts a small set of transitions via `mlx5_sf_state_update_check()`; external-controller support is explicitly limited to ECPF eswitch manager devices.

Study notes: user-provided `sfnum` is mandatory and uniqueness is enforced by hardware-table allocation; activation can preconfigure default max IO EQs for the vport before enabling the SF HCA.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/sf_tracepoint.h`
Purpose: tracepoints for SF allocation, activation, deactivation, free, and state updates.

Important symbols/configuration: standalone events cover add/free/hardware-allocation/deferred-free, plus an event class for activate/deactivate and a state-update event with explicit VHCA state.

Dependencies/integration: used by SF devlink and hardware-table code.

Risks: mostly observability-only.

Study notes: trace payloads consistently include port index, controller, and hardware function ID, making cross-file correlation easier.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/vhca_tracepoint.h`
Purpose: tracepoint for incoming VHCA state events.

Important symbols/configuration: `mlx5_sf_vhca_event` logs device name, hardware function ID, software function ID (`sfnum`), and new VHCA state.

Dependencies/integration: emitted from `mlx5_vhca_event_notify()`.

Risks: none.

Study notes: this is the lowest-level visibility point before higher-level SF notifiers react.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/hw_table.c`
Purpose: hardware-side SF ID allocator and recycler. It maps user/controller-specific SF numbers to hardware function IDs, issues FW allocate/deallocate commands, tracks pending deletes, and exposes devlink resource accounting.

Important symbols/configuration: `mlx5_sf_hw_table` contains two controller domains (`LOCAL` and `EXTERNAL`), each with `mlx5_sf_hw` entries storing `usr_sfnum`, `allocated`, `pending_delete`; `mlx5_sf_sw_to_hw_id()` converts software slot to hardware function ID using per-controller base ID.

Dependencies/integration: uses SF command wrappers, VHCA state queries/events, devlink resources, eswitch helper `mlx5_esw_sf_max_hpf_functions()`, and parent `priv.sf_hw_table`.

Risks: deferred delete relies on a later VHCA event reaching `ALLOCATED`; if events are missed, `mlx5_sf_hw_table_destroy()` force-deallocates remaining SFs; uniqueness is only per-controller table; allocation failure after `ALLOC_SF` is carefully unwound with `DEALLOC_SF`.

Study notes: external-controller SFs are additionally armed for VHCA events at allocation time because the manager must observe their state changes asynchronously.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/mlx5_ifc_vhca_event.h`
Purpose: local IFC schema definitions for VHCA state command input/output layouts.

Important symbols/configuration: enumerated VHCA states (`INVALID`, `ALLOCATED`, `ACTIVE`, `IN_USE`, `TEARDOWN_REQUEST`); bitfield structs for query/modify VHCA state commands and field-select masks.

Dependencies/integration: consumed by `sf/vhca_event.c` and likely any code building `MLX5_SET/GET` accesses for VHCA state.

Risks: ABI-critical; field widths/order must match firmware exactly.

Study notes: `sw_function_id` and `arm_change_event` are the key programmable fields.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/priv.h`
Purpose: private SF-internal declarations shared across SF implementation files.

Important symbols/configuration: prototypes for SF alloc/dealloc, HCA enable/disable, software-to-hardware ID translation, and hardware-table helpers.

Dependencies/integration: used within `core/sf/*`.

Risks: none.

Study notes: thin glue header, keeping SF-private APIs out of broader mlx5 headers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/sf.h`
Purpose: public-facing SF manager API with Kconfig stubs.

Important symbols/configuration: exposes SF hardware table, notifiers, devlink port operations, and table-empty checks when `CONFIG_MLX5_SF_MANAGER` is enabled.

Dependencies/integration: lets core init/uninit paths call SF manager hooks unconditionally.

Risks: behavior disappears behind config stubs.

Study notes: this header is the bridge from core bring-up to the SF manager subsystem.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.c`
Purpose: VHCA state event subsystem. It arms firmware for per-function state changes, converts EQ notifications into queried state snapshots, traces them, and fans them out over a blocking notifier chain.

Important symbols/configuration: `mlx5_vhca_event_init()` allocates `MLX5_DEV_MAX_WQS` singlethread workqueues; `mlx5_vhca_state_change_notifier()` turns each EQE into queued work keyed by `function_id % MLX5_DEV_MAX_WQS`; `mlx5_vhca_event_notify()` re-queries state, rearms events, emits tracepoint, and calls notifier chain listeners.

Dependencies/integration: uses EQ notifier registration, VHCA IFC definitions, command mailbox wrappers, and consumer notifiers from SF device discovery, SF devlink state, and SF hardware table cleanup.

Risks: event delivery is async and re-query based, so state is “current when worker runs”, not necessarily exactly what the EQE first reported; failure to query silently drops notification; cleanup must stop EQ notifiers and flush all workqueues.

Study notes: `mlx5_vhca_state_cap_handle()` is the capability-programming hook that asks firmware to generate all relevant VHCA state events during device setup.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.h`
Purpose: VHCA event public interface and stubs.

Important symbols/configuration: defines `struct mlx5_vhca_state_event`, capability predicate `mlx5_vhca_event_supported()`, lifecycle APIs, notifier registration, and workqueue enqueue/flush helpers when `CONFIG_MLX5_SF` is enabled.

Dependencies/integration: used throughout SF code and core bring-up.

Risks: most APIs vanish entirely in the `#else` path except a few stubs, so callers must rely on the header’s conditional surface.

Study notes: support predicate uses `MLX5_CAP_GEN_MAX(dev, vhca_state)`, not a compile-time constant alone.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.c`
Purpose: shared-devlink attachment for PFs, keyed by serial/VPD identity.

Important symbols/configuration: `mlx5_shd_init()` reads PCI VPD, prefers keyword `"V3"` and falls back to standard serial-number keyword, trims trailing spaces, then calls `devlink_shd_get()` with empty `devlink_ops`; `mlx5_shd_uninit()` drops the shared instance.

Dependencies/integration: PCI VPD helpers, shared devlink API, PF detection.

Risks: no shared-devlink object is created if VPD is absent or lacks usable serial data; since ops are empty, this file only establishes identity/sharing, not behavior.

Study notes: the 2025 copyright and `devlink_shd_get/put` usage make this file notably newer than most of the subset.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.h`
Purpose: declarations for shared-devlink init/uninit.

Important symbols/configuration: `mlx5_shd_init()` and `mlx5_shd_uninit()`.

Dependencies/integration: included by core init/teardown logic elsewhere.

Risks: none.

Study notes: minimal header, no config stubs visible here.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sriov.c`
Purpose: SR-IOV control plane for mlx5 PFs, including VF enable/disable, VF MSI-X sizing, stored GUID restoration, and VF event notifiers.

Important symbols/configuration: `mlx5_device_enable_sriov()` enables eswitch SR-IOV, enables each VF HCA, sets default dynamic MSI-X count, restores IB GUID/policy state, and marks `vfs_ctx[vf].enabled`; `mlx5_device_disable_sriov()` disables HCAs, tears down eswitch SR-IOV, and waits for outstanding FW page return using `page_counters[MLX5_VF/MLX5_EC_VF]`; `mlx5_core_sriov_configure()` is the PCI callback.

Dependencies/integration: PCI SR-IOV core, eswitch, dynamic VF MSI-X helpers from `pci_irq.c`, page allocator wait logic, devlink locking, and per-VF blocking notifier chains.

Risks: VF enable failures are logged and skipped, so the loop may partially succeed; page-wait behavior differs across num-VF changes, driver unload, ECPF, and EC SR-IOV; stored GUID restore only runs for IB port type and only if prior state exists.

Study notes: `mlx5_get_max_vfs()` has a special ECPF-eswitch-manager path that queries total host VFs from firmware rather than PCI SR-IOV alone.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/Makefile`
Purpose: build-time include-path adjustment for steering sources.

Important symbols/configuration: `subdir-ccflags-y += -I$(src)/..` adds parent directory headers to compile flags.

Dependencies/integration: Kbuild only.

Risks: none.

Study notes: indicates steering code expects to include mlx5 core headers via parent-relative paths.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/Makefile`
Purpose: same compile-flag pattern for HWS steering subdirectory.

Important symbols/configuration: adds `-I$(src)/..`.

Dependencies/integration: Kbuild only.

Risks: none.

Study notes: keeps HWS code able to include nearby internal headers without deep relative paths.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.c`
Purpose: large action-object implementation for HWS steering. It validates supported action combinations, allocates/fixes up STCs, creates concrete HWS action objects (drop/table/counter/tag/vport/reformat/modify-header/range/sampler/dest-array/etc.), encodes runtime WQE setters, and manages shared common resources.

Important symbols/configuration: `action_order_arr` defines allowed action ordering; `mlx5hws_action_type_str[]` provides enum-to-string mapping; shared STCs are reference-counted in `ctx->common_res.shared_stc`; `mlx5hws_action_alloc_single_stc()` is the key primitive that allocates a pool chunk and programs firmware STC objects, including mirror programming for FDB tables; template processing builds setter functions like `hws_action_setter_modify_header`, `..._push_vlan`, `..._hit`, etc. for later fast rule installation.

Dependencies/integration: deeply tied to HWS internals: pools, patterns, args, definers, forward tables, send queues, context caps, STC firmware commands, FDB mirror semantics, ASO meter objects, and modify-header encoding helpers.

Risks: highly stateful and concurrency-sensitive around `ctx->ctrl_lock`; many action types have special firmware fixups depending on table direction and mirror state; resource lifetimes are complex, especially for shared STCs, shared args, multi-pattern modify-header actions, range tables, and mirror RTC/STC objects; validation is mostly local to HWS/FDB paths and rejects unsupported flag combinations aggressively.

Study notes: there are two distinct phases: object creation/destruction and action-template runtime programming. The runtime setters translate abstract action objects plus per-rule data into STE/WQE fields, while creation time builds firmware-side reusable STC/arg/pattern infrastructure.
