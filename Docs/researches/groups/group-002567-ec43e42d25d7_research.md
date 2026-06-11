## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.h`
- Purpose: central internal header for mlx5 flow steering. It defines the in-memory object model for namespaces, priorities, flow tables/groups/entries/rules, counter objects, and steering backends.
- Important symbols: `struct fs_node` is the common tree node with locking, refcounting, versioning, and HW/SW delete hooks. `struct mlx5_flow_table`, `struct mlx5_flow_group`, `struct fs_fte`, and `struct mlx5_flow_rule` build the flow graph. `struct mlx5_flow_root_namespace` adds backend-specific state and `chain_lock`.
- Configuration/constants: FDB chain/prio constants (`FDB_TC_MAX_CHAIN`, `FDB_TC_MAX_PRIO`, etc.) encode tc/eswitch flow-table layout assumptions. `MLX5_ST_SZ_DW_MATCH_PARAM` computes match buffer size with a compile-time reserved-field check.
- Dependencies: Linux core types (`refcount`, `rhashtable`, `llist`, `xarray`, semaphores/mutex/list APIs), public mlx5 flow headers, and steering backend headers `fs_dr.h` and `fs_hws.h`.
- Integration role: this header is the ABI between fs core, flow-table management, rule programming, counter handling, and backend-specific DR/HWS implementations. Many C files rely on the unions and enum modes here to select FW/SW/HWS ownership.
- Risks: multiple objects have backend unions keyed only by mode/owner, so misuse can corrupt the wrong representation. Locking is split across node RW semaphores, FT mutexes, and root `chain_lock`; callers must respect object-specific comments such as `next_ft` access rules.
- Study notes: understand the object tree and the `MLX5_CAP_FLOWTABLE_TYPE` dispatch macro first; most higher-level FS code will be manipulating these structs indirectly through helper APIs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_counters.c`
- Purpose: implements flow counter allocation, pooling, periodic bulk polling, cached query APIs, and local wrapper objects for already-acquired counters.
- Important symbols: `struct mlx5_fc_stats` owns the xarray of aging counters, workqueue, bulk-query buffer, and `mlx5_fs_pool`. `mlx5_fc_create/destroy/query` are the main public APIs. `mlx5_fc_local_create/get/put` manage refcounted local-only counter descriptors.
- Dependencies: firmware command helpers from `fs_cmd.h`, generic pooling from `fs_pool.h`, device state from `mlx5_core.h`, and xarray/workqueue/kernel allocators.
- Integration role: aging counters are inserted into an xarray and asynchronously refreshed by `mlx5_fc_stats_work`; query callers can read raw cached totals or delta-since-last-read values. Pool-backed counters reduce FW allocation overhead when `flow_counter_bulk_alloc` is supported.
- Concurrency model: the big synchronization note matters. Bulk polling iterates the xarray under `xas_lock`, drops it around HW bulk queries, and uses `lastuse` timestamps to avoid updating counters created after a query started.
- Risks: `mlx5_fc_query_cached()` mutates `lastbytes/lastpackets`, so it is stateful and not a pure read. Pool/free paths distinguish `SINGLE`, `POOL_ACQUIRED`, and `LOCAL`; wrong type handling leaks FW counters or double-frees local wrappers. Bulk-buffer growth is one-way and allocation failure is tolerated with degraded behavior.
- Study notes: follow the three layers separately: single-counter FW allocation, pool bulk allocation/release, and periodic stats refresh. The code is structured so bulk pools optimize allocation, while bulk query optimizes readback.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.c`
- Purpose: tracks available firmware flow-table sizes from a software-maintained pool model because firmware does not report usage.
- Important symbols: static `FT_POOLS[]` defines supported table sizes plus a special size `1` for termination tables; `struct mlx5_ft_pool` stores remaining table counts per size bucket.
- Configuration: each size pool gets `16 MiB / pool_size` slots, derived from `FT_SIZE`. `mlx5_ft_pool_get_avail_sz()` filters by requested size and device capability `log_max_ft_size`.
- Dependencies: `MLX5_CAP_FLOWTABLE_TYPE` from `fs_core.h` and device-private storage `dev->priv.ft_pool`.
- Integration role: callers ask for an allocatable FT size compatible with a table type and desired size; the pool decrements internal availability and later restores it with `mlx5_ft_pool_put_sz()`.
- Risks: this is an approximation of firmware behavior, not firmware-backed accounting. Mismatched `put_sz()` calls or forgotten puts will skew availability permanently for the device lifetime. `MLX5_FS_MAX_POOL_SIZE` requests prefer the largest suitable remaining pool, which can increase fragmentation.
- Study notes: this is separate from `fs_pool.c`; this file manages size-class capacity, not generic bitmap-based unit allocation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.h`
- Purpose: public internal declarations for the flow-table size pool.
- Important symbols: `mlx5_ft_pool_init/destroy/get_avail_sz/put_sz`.
- Dependencies: `linux/mlx5/driver.h` and `fs_core.h` for `enum fs_flow_table_type`.
- Integration role: gives other FS code a minimal interface to reserve/release FT size classes without exposing the implementation struct.
- Risks: no ownership annotations in the interface; correctness depends on balanced `get_avail_sz()` and `put_sz()` usage.
- Study notes: read together with `fs_ft_pool.c`; the header is intentionally thin.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.c`
- Purpose: generic pooled allocator for “bulks” of homogeneous resources, using bitmaps and three usage lists (`unused`, `partially_used`, `fully_used`).
- Important symbols: `mlx5_fs_bulk_bitmap_alloc/init/cleanup/get_free_amount`, `mlx5_fs_pool_init/cleanup/acquire_index/release_index`. Internal helpers allocate/free bulks and move list membership as occupancy changes.
- Dependencies: generic kernel bitmap/list/mutex infrastructure plus pool callbacks supplied by resource-specific code such as flow counters.
- Integration role: abstracts reusable bulk allocation logic away from any specific FW object. Resource-specific code only supplies `bulk_create`, `bulk_destroy`, and threshold update policy.
- Concurrency: `pool_lock` protects list movement and unit counters. Acquisition prefers partially-used bulks, then unused bulks, then creates a new bulk.
- Risks: release path can physically destroy a fully freed bulk when `available_units > threshold`; resource-specific thresholds directly affect churn. `mlx5_fs_bulk_release_index()` treats releasing an already-free slot as error. Some comments suggest API mismatch (“would rather return void”), indicating legacy semantics.
- Study notes: understand the list state machine first; almost all behavior is “which list is this bulk in after an acquire/release?”

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.h`
- Purpose: type definitions and prototypes for the generic bulk pool framework.
- Important symbols: `struct mlx5_fs_bulk`, `struct mlx5_fs_pool_index`, `struct mlx5_fs_pool_ops`, `struct mlx5_fs_pool`.
- Dependencies: `linux/mlx5/driver.h` for device type and kernel list/mutex infrastructure through included headers.
- Integration role: defines the callback contract resource-specific users must implement and the state layout shared with `fs_pool.c`.
- Risks: pool users manipulate `struct mlx5_fs_pool_index` values that are only valid for the lifetime of the referenced bulk; stale indices would be unsafe.
- Study notes: the API is deliberately low-level; callers should wrap it with resource-specific helpers instead of exposing raw pool indices widely.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw.c`
- Purpose: firmware/HCA management layer covering adapter queries, capability discovery, HCA init/teardown, firmware flashing via `mlxfw`, and running/pending firmware version queries.
- Important symbols: `mlx5_query_hca_caps()` conditionally pulls capability pages based on previously-read general caps. The `mlx5_mlxfw_dev` wrapper and `mlx5_mlxfw_dev_ops` adapt mlx5 register operations to the generic `mlxfw` flashing framework.
- Dependencies: core command/register access helpers, capability macros, `mlxfw` library, PCI/NIC state helpers from other core code, and timeout helpers from `lib/tout.h`.
- Integration role: early device bring-up calls `mlx5_query_hca_caps()` and `mlx5_cmd_init_hca()`. Firmware update paths use MCC/MCDA/MCQI/MCQS/MIRC register helpers to lock update handles, stream components, verify/activate images, and query versions.
- ABI/tooling relevance: register field packing uses `MLX5_SET/GET/ADDR_OF` macros throughout; this code is tightly bound to firmware ABI layouts and command opcodes.
- Risks: many “cap present?” checks gate register access; skipping them would cause invalid FW commands. `mlx5_reg_mcda_set()` assumes size is DW-aligned (`dw_size = size >> 2`) and converts payload words with `htonl`, so caller-provided alignment matters. Version-query code treats `U32_MAX` as failure sentinel and `0` as “no pending image”.
- Study notes: split the file mentally into four areas: adapter identity, capability enumeration, HCA lifecycle, and `mlxfw` FSM adapter.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.c`
- Purpose: handles firmware reset orchestration, especially synchronized PCI/FW update resets signaled through MFRL and general EQ events.
- Important symbols: `struct mlx5_fw_reset` owns flag bits, work items, timer, completion, chosen reset method, and result code. Work handlers implement request/unload/reload/now/abort flows.
- Dependencies: devlink params/reporting, fw tracer reload, timeout helpers, health polling/error-state helpers, SF table checks, PCI config/reset APIs, and EQ notifier infrastructure.
- Integration role: exposes user-visible reset controls (`mlx5_fw_reset_set_reset_sync`, live patch, wait/verify helpers) and reacts to firmware-generated sync-reset events. The code coordinates driver unload/reload with physical PCI reset actions such as link toggle or hot reset.
- Concurrency/state: reset state is tracked in bitflags (`RESET_REQUESTED`, `PENDING_COMP`, `RESET_IN_PROGRESS`, etc.) and driven by a singlethread workqueue plus a timer/delayed timeout. External reset requests may be NACKed based on policy, capability, or inability to lock devlink.
- Risks: sequencing is delicate. Health polling is stopped/restarted around reset windows; missed clears of `RESET_REQUESTED` would leave timers/work armed. `mlx5_sync_pci_reset()` depends on all sibling PCI functions matching expected device IDs, so mixed-function bridges block reset. Some flows set `RELOAD_REQUIRED` to recover after partial failures.
- Study notes: track the event lifecycle from `fw_reset_event_notifier()` to the specific work item, then to either unload/reload or immediate PCI reset. The distinction between firmware-initiated external resets and driver-initiated pending completion is important.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.h`
- Purpose: declarations for the firmware reset subsystem.
- Important symbols: query/set/wait/verify lifecycle APIs plus event start/stop, drain, init, and cleanup entry points.
- Dependencies: `mlx5_core.h` and `netlink_ext_ack` via included headers.
- Integration role: lets core init/teardown and devlink-facing code use the reset machinery without exposing internal flags/work structs.
- Risks: call ordering matters but is not encoded in the interface; e.g. event start/stop and drain assume successful init.
- Study notes: use this as the map of externally consumed reset operations; implementation details live entirely in `fw_reset.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/health.c`
- Purpose: detects fatal device health conditions, reports them through devlink health reporters, triggers recovery, and maintains firmware log timestamps.
- Important symbols: sensor helpers (`sensor_pci_not_working`, `sensor_fw_synd_rfr`, `mlx5_health_check_fatal_sensors`), error-state entry (`mlx5_enter_error_state`), SW reset recovery (`mlx5_error_sw_reset`), polling timer (`poll_health`), and reporter creation/work handlers.
- Dependencies: device health buffer MMIO (`dev->iseg`), devlink health reporter APIs, fw tracer/core dump helpers, VSC semaphore operations, PCI status, timeout helpers, and workqueue/timer infrastructure.
- Integration role: periodic polling inspects the health buffer and NIC interface state, reports syndrome changes or missed heartbeats, and escalates fatal conditions to recovery or unload. Reporter ops expose diagnose/dump/recover hooks to userspace.
- Concurrency/state: `dev->state`, `dev->intf_state_mutex`, workqueue items, and `MLX5_DROP_HEALTH_WORK` coordinate whether recovery/reporting is still allowed. Timer-driven polling re-arms itself unless disabled.
- Risks: this code mixes MMIO reads, device-state transitions, and recovery actions; stale PCI access or channel-offline cases are explicitly treated as nonrecoverable in several paths. `print_health_info()` is only meaningful if the syndrome buffer is still readable. PF/VF/ECPF reporters have different dump/recovery capabilities and graceful periods.
- Study notes: the main loop is: detect fatal sensor or repeated missed health counter, snapshot syndrome, report via devlink, and possibly recover by unloading/recovering the device. The health buffer format fields printed here are a useful guide to firmware failure triage.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/hwmon.c`
- Purpose: registers mlx5 temperature sensors with the Linux hwmon subsystem using the MTMP/MTCAP firmware registers.
- Important symbols: `struct mlx5_hwmon` collects channel descriptors/config arrays and the registered hwmon device. `mlx5_hwmon_query_mtmp()` is the central register accessor. `mlx5_hwmon_read/write/read_string/is_visible` implement hwmon ops.
- Configuration: module sensors are mapped starting at sensor index 64. Firmware temperatures are in 0.125 C units and converted to millidegrees via `mtmp_temp_to_mdeg`.
- Dependencies: hwmon core, mlx5 register field macros, module-count query API, bitmap helpers, and public port/device headers.
- Integration role: on registration, the driver discovers ASIC sensor count and optional module thermal monitoring, fills per-channel labels from MTMP, enables max-temp tracking, and exposes temperature/current-max/critical-threshold/reset-history attributes.
- Risks: module monitoring capability is inferred by querying the mapped module sensor and checking whether `temperature` is nonzero; that is a heuristic tied to current firmware behavior. Initialization allocates several dynamically sized arrays and aborts on partial failures. Reads are per-access register transactions, so user polling can create FW traffic.
- Study notes: the file is mostly hwmon plumbing around MTMP. The interesting device-specific parts are sensor indexing, label extraction, and max-temp enable/reset semantics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/hwmon.h`
- Purpose: optional hwmon interface declarations with compile-time stubs when `CONFIG_HWMON` is disabled.
- Important symbols: `mlx5_hwmon_dev_register`, `mlx5_hwmon_dev_unregister`, and `hwmon_get_sensor_name`.
- Dependencies: `linux/mlx5/driver.h`; the `struct mlx5_hwmon` type is consumed opaquely here.
- Integration role: lets the rest of mlx5 core call hwmon registration unconditionally without sprinkling `#ifdef CONFIG_HWMON`.
- Risks: only register/unregister are stubbed in the `#else` path; `hwmon_get_sensor_name` is declared only in the enabled path, so consumers must remain inside matching config guards.
- Study notes: this is a standard kernel optional-feature header pattern.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ethtool.c`
- Purpose: IPoIB-specific ethtool glue layered over the common mlx5e ethtool helpers, plus InfiniBand link-speed translation logic.
- Important symbols: `mlx5i_ethtool_ops` and `mlx5i_pkey_ethtool_ops`. Most handlers just forward to `mlx5e_ethtool_*`. The unique logic is in `mlx5i_get_link_ksettings()` and the PTYS width/rate conversion helpers.
- Dependencies: IPoIB private accessors from `ipoib.h`, common Ethernet helpers from `en/fs_ethtool.h`, and IB port query API `mlx5_query_ib_port_oper`.
- Integration role: exposes stats, ring/channel/coalesce/TS info, flow steering configuration, firmware flashing, and link settings on RDMA netdevices backed by mlx5 IPoIB.
- Risks: `mlx5i_set_channels()` forbids channel-count changes when sub-interfaces exist. `mlx5i_set_rxnfc()` explicitly rejects `ETHER_FLOW` rules, reflecting that IPoIB RX flow steering differs from Ethernet expectations. Link speed reporting depends on width/rate enums being recognized; unknown values become `SPEED_UNKNOWN`.
- Study notes: most behavior is inherited from mlx5e; the IPoIB-specific value here is the policy restrictions and IB speed calculation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.c`
- Purpose: primary IPoIB RDMA netdevice implementation for mlx5, including profile setup, underlay QP/TIS management, RX/TX resource wiring, open/close paths, multicast attach/detach, and RDMA netdev allocation.
- Important symbols: `mlx5i_nic_profile`, `mlx5i_init/open/close`, underlay QP helpers (`create/init/uninit/destroy`), TIS creation, RX flow-steering setup, and `mlx5_rdma_rn_get_params()` export.
- Dependencies: RDMA verbs, mlx5 flow steering, common mlx5e channel/resource/FS/stat APIs, and multicast group attach/detach command helpers.
- Integration role: bridges RDMA netdev infrastructure with mlx5e datapath primitives. It builds an IPoIB-specific profile that disables unsupported RQ/CQE-compression modes, creates an underlay UD QP, ties RX underlay QPN into flow steering, and uses mlx5e channels for actual packet I/O.
- Risks: open/close ordering is strict: QP state, FS underlay attachment, channels, RX update, activation; failures unwind stepwise. Parent/child sub-interface accounting relies on RTNL and reference discipline. `mlx5i_change_mtu()` performs a safe parameter switch under `state_lock`; child interfaces use different MTU semantics in `ipoib_vlan.c`.
- Study notes: separate “RDMA netdev plumbing” from “mlx5e profile/datastructures”. The underlay QP is the core IPoIB-specific hardware object.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.h`
- Purpose: shared declarations and struct layout for mlx5 IPoIB support.
- Important symbols: `struct mlx5i_priv` extends `rdma_netdev` with underlay QP/TIS, pkey/QKey, sub-interface bookkeeping, QPN hash table, and embedded `mlx5e_priv` storage. Also defines WQE layout `struct mlx5i_tx_wqe` and helper macro `MLX5I_SQ_FETCH_WQE`.
- Configuration/constants: IPoIB encapsulation lengths, `MLX5I_MAX_NUM_TC`, default hard-header composition.
- Dependencies: conditional on `CONFIG_MLX5_CORE_IPOIB`; includes public flow-steering headers and mlx5e definitions.
- Integration role: this is the contract between `ipoib.c`, `ipoib_vlan.c`, TX datapath code, and ethtool glue. The `mlx5i_epriv()` macro is the key bridge from RDMA netdev private memory to the embedded mlx5e private object.
- Risks: the flexible-array layout in `mlx5i_priv` assumes allocation packs `mlx5e_priv` immediately after the IPoIB header; any mismatch in `sizeof_priv` usage would break casting. Many helpers are only declared under config guard.
- Study notes: understand the private memory layout and the QPN-to-netdev mapping support before reading child-interface code.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib_vlan.c`
- Purpose: implements PKey child/sub-interface support for mlx5 IPoIB, including QPN-to-netdev hash table management and child-specific open/close/profile behavior.
- Important symbols: `struct mlx5i_pkey_qpn_ht`, `mlx5i_pkey_add_qpn/del_qpn/get_netdev`, child netdev ops, and `mlx5i_pkey_nic_profile`.
- Dependencies: hash table/list/spinlock primitives, parent-interface helpers from `ipoib.c`, and common mlx5e open/close/TIS/QP logic.
- Integration role: child interfaces share parent RX resources and QPN hash table but own their own underlay QP/TIS and channels. The parent-child link is maintained via `mlx5i_parent_get/put`.
- Risks: `mlx5i_pkey_del_qpn()` looks up without locking before taking `ht_lock`, so correctness assumes no concurrent deletion of the same node outside expected lifecycle/NAPI constraints. Child RX queue count must not be less than the parent’s `real_num_rx_queues`. Open/close unwinding differs from the parent because RX resources are shared.
- Study notes: the file’s two concerns are separate: a small QPN lookup table for packet demux and an alternate mlx5e profile for child interfaces.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/irq_affinity.c`
- Purpose: assigns/shared IRQ vectors to CPUs based on affinity masks and per-CPU load accounting.
- Important symbols: `cpu_get_least_loaded()`, `irq_pool_request_irq()`, `irq_pool_find_least_loaded()`, `mlx5_irq_affinity_request()`, and `mlx5_irq_affinity_irq_release()`.
- Dependencies: mlx5 IRQ pool abstraction (`mlx5_irq`, `mlx5_irq_pool`), xarray-backed IRQ indexing, PCI MSI-X vector helpers, cpumask APIs, and auxiliary device sysfs IRQ exposure for SF pools.
- Integration role: consumers request an IRQ for a desired affinity mask; the code either reuses a compatible least-loaded IRQ or allocates a new one, while updating per-CPU load counts and threshold-based diagnostics.
- Risks: affinity behavior differs between pool types; for SF pools mask matching is effectively subset-based sharing. CPU load tracking uses the first CPU in the final affinity mask and must be kept balanced on release. `cpu_get_least_loaded()` increments the selected CPU inline, while other paths separately call `cpu_get`, so callers must preserve those conventions.
- Study notes: the two thresholds matter: `min_threshold` decides reuse versus allocate-new, and `max_threshold` only emits overload debug messages.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/debugfs.c`
- Purpose: exposes read-only LAG state through debugfs.
- Important symbols: `type_show`, `port_sel_mode_show`, `state_show`, `flags_show`, `mapping_show`, `members_show`, and the add/remove helpers.
- Dependencies: `lag.h`, debugfs, seq_file helpers, and LAG query helpers like `mlx5_get_str_port_sel_mode()` and `mlx5_infer_tx_enabled()`.
- Integration role: provides lightweight observability into active LAG mode, port-selection mode, state, flags, bucket mapping, and member device names under each device’s debugfs tree.
- Risks: most show functions return `-EINVAL` when LAG is inactive, so consumers must tolerate disappearing/invalid views. Output depends on holding `ldev->lock` only while snapshotting state; formatting happens after unlock.
- Study notes: useful as a reference for what LAG state the driver considers externally meaningful.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.c`
- Purpose: core implementation of mlx5 link aggregation across peer PFs, including bonding event tracking, mode selection, LAG FW object lifecycle, shared-FDB setup, demux flow tables, port mapping, and device/netdev membership management.
- Important symbols: `struct mlx5_lag` lifecycle helpers (`mlx5_lag_dev_alloc`, add/remove mdev/netdev), mode control (`mlx5_activate_lag`, `mlx5_disable_lag`, `mlx5_deactivate_lag`, `mlx5_modify_lag`), bonding work (`mlx5_do_bond_work`, `mlx5_lag_netdev_event`), demux APIs, and many exported query helpers.
- Dependencies: bonding notifier APIs, devcom peer coordination, eswitch/shared-FDB/offload helpers, flow-steering APIs, port-speed APIs, debugfs, multipath/mpesw/port-selection submodules, and many core mlx5 command helpers.
- Integration role: this is the orchestration layer that decides when hardware LAG should exist based on netdev bonding state and device capabilities. It coordinates firmware `CREATE_LAG`/`MODIFY_LAG`/`DESTROY_LAG`, optional hash-based port selection, SR-IOV/shared-FDB specifics, active-backup drop rules, demux tables, and rescanning auxiliary devices when mode changes affect IB/eswitch consumers.
- Concurrency/state: global `lag_lock` protects quick queries; `ldev->lock` protects mode/state transitions; devcom component locks serialize cross-device changes. Workqueue-based rebonding avoids doing heavy reconfiguration in notifier context.
- Risks: this file has dense policy. Correctness depends on consistent mapping between xarray indices, device indices, and “sequence” positions (`master` first). Active-backup and hash modes have different port-map semantics; shared-FDB activation temporarily removes/re-adds devices. Error unwinding during activation can trigger driver rescans and rep reloads. Many decisions are capability- and eswitch-mode-sensitive.
- Study notes: read in layers: membership management, bond tracker updates, LAG create/modify/destroy, then special cases (shared FDB, MPESW, demux rules, speed propagation). The master-device marking via xarray mark is central to deterministic ordering.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.h`
- Purpose: declarations, flags, enums, and inline helpers for the LAG subsystem.
- Important symbols: `enum mlx5_lag_mode`, `struct lag_func`, `struct lag_tracker`, `struct mlx5_lag`, xarray master mark `MLX5_LAG_XA_MARK_MASTER`, readiness and support helpers, and iteration macros `mlx5_ldev_for_each` / `_reverse`.
- Dependencies: debugfs, xarray, public mlx5 flow-steering headers, and internal submodule headers `mp.h`, `port_sel.h`, `mpesw.h`.
- Integration role: defines the shared state manipulated by `lag.c`, `debugfs.c`, and other LAG-aware subsystems. Inline helpers abstract xarray lookups, support checks, active-state checks, and device-index translations.
- Risks: iteration macros hide nontrivial control flow and depend on helper return conventions; misuse could skip entries or run past expected bounds. `struct mlx5_lag` is large and multi-role, mixing workqueues, flow tables, xarrays, and policy state.
- Study notes: keep the distinction clear between xarray index, device index (`mlx5_get_dev_index`), and logical LAG sequence number. That distinction explains much of the surrounding code.
