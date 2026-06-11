## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eswitch_offloads_termtbl.c`
- **Purpose/integration:** Implements shared “termination tables” for eswitch FDB offloads when a rule needs RX VLAN push or uplink hairpin behavior that cannot live directly on the original FTE. `mlx5_eswitch_add_termtbl_rule()` rewrites eligible vport destinations to flow-table destinations and installs the real terminal action in a 1-entry FDB termination table.
- **Key symbols/deps:** `struct mlx5_termtbl_handle` caches `{flow_act,dest}` to `termtbl/rule/ref_count`; hash/compare use `jhash`, VLAN fields, vport number/VHCA, and optional `pkt_reformat`. Depends on flow-steering APIs from `fs_core.h`/`linux/mlx5/fs.h`, eswitch state (`esw->offloads.termtbl_tbl`, mutex), and TC attrs from `en_tc.h`.
- **Risks/study notes:** `mlx5_eswitch_termtbl_actions_move()` mutates the caller’s `flow_act` in place and relies on revert logic on failure; `mlx5_eswitch_termtbl_put()` drops the mutex before destroying hardware, so lifetime correctness depends on refcount reaching zero only once; compare/hash include raw `pkt_reformat` object bytes, so object layout stability matters.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/events.c`
- **Purpose/integration:** Central event dispatcher for mlx5 core async EQEs. It registers notifier entries for selected event types, handles a few in-core concerns locally (temperature, module, PCIe power), and forwards many firmware events unchanged to upper consumers (`mlx5e`, `mlx5_ib`) through `fw_nh`.
- **Key symbols/deps:** `struct mlx5_events` owns a singlethread workqueue, copied notifier table, `fw_nh` atomic notifier chain, `sw_nh` blocking notifier chain, PME stats, and deferred `pcie_core_work`. `mlx5_events_start()/stop()` bind/unbind via `mlx5_eq_notifier_register()`. Optional HWMON integration prints sensor names when `CONFIG_HWMON` is enabled.
- **Risks/study notes:** `MLX5_EVENT_TYPE_GENERAL_EVENT` is registered twice on purpose, once for `pcie_core()` and once for `forward_event()`, so subtype filtering matters; workqueue teardown relies on `flush_workqueue()` after unregister; stats increments are unsynchronized but probably acceptable for counters.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.c`
- **Purpose/integration:** Low-level command/register wrapper layer for FPGA/Innova support. It exposes register access (`FPGA_ACCESS_REG`, `FPGA_CAP`, `FPGA_CTRL`) plus FPGA-specific QP lifecycle and counter queries.
- **Key symbols/deps:** `mlx5_fpga_access_reg()` enforces 4-byte alignment and `MLX5_FPGA_ACCESS_REG_SIZE_MAX`; `mlx5_fpga_sbu_caps()` walks extended caps memory in register-sized chunks; QP helpers build IFC command payloads with `MLX5_SET/GET` and call `mlx5_cmd_exec_*`.
- **Risks/study notes:** The SBU caps loop uses pointer arithmetic on `void *caps`, which is a GNU C extension; error logging is informative but most APIs return first failure without rollback; ABI coupling is tight to firmware IFC layouts, so these helpers are binary-tooling sensitive.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.h`
- **Purpose/integration:** Public internal header for FPGA command-side enums, status/query structs, QP field selectors, and exported helper prototypes used by higher FPGA core/connection layers.
- **Key symbols/deps:** Declares FPGA IDs/images/status enums, `struct mlx5_fpga_query`, `struct mlx5_fpga_qp_counters`, and command entry points like `mlx5_fpga_create_qp()` / `mlx5_fpga_access_reg()`. Depends only on `linux/mlx5/driver.h` types.
- **Risks/study notes:** This file is effectively the contract between `core.c`, `conn.c`, and `sdk.c`; enum values must match firmware expectations exactly, especially `mlx5_fpga_status` and QP field masks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.c`
- **Purpose/integration:** Builds a host-side RC QP/CQ transport to an FPGA sandbox QP, including DMA buffer mapping, send/receive posting, CQ processing, RoCE GID setup, and device-scoped resources (`UAR`, `PD`, `mkey`).
- **Key symbols/deps:** Core entry points are `mlx5_fpga_conn_create()`, `mlx5_fpga_conn_destroy()`, `mlx5_fpga_conn_send()`, plus device init/cleanup. Internally it creates CQ/WQ/QP objects with mlx5 core helpers, mirrors state transitions with an FPGA QP via `mlx5_fpga_*qp*()` from `cmd.c`, and uses callbacks from `sdk.h` for RX/TX completion.
- **Risks/study notes:** Receive posting loop in `mlx5_fpga_conn_connect()` allocates until posting fails, using `-EBUSY` as the natural queue-full stop; backlog flushing in `mlx5_fpga_conn_flush_send_bufs()` does not remove list nodes before callback, so callers should not assume list cleanliness; correctness depends heavily on ordering barriers (`dma_wmb`, `wmb`) and on `qp.active` race handling around CQ/tasklet teardown.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.h`
- **Purpose/integration:** Declares the in-driver FPGA connection object layout and the host-side APIs for creating/destroying a connection and sending buffers.
- **Key symbols/deps:** `struct mlx5_fpga_conn` embeds FPGA QP state (`fpga_qpc/fpga_qpn`), a CQ bundle (`mlx5_cqwq`, `mlx5_core_cq`, tasklet), and a host QP bundle with separate SQ/RQ accounting and backlog list. Depends on mlx5 CQ/QP headers plus local `fpga/core.h`, `fpga/sdk.h`, and `wq.h`.
- **Risks/study notes:** The struct layout exposes concurrency hotspots directly: SQ state is spinlocked, RQ is not, and `active` gates many fast paths. Useful study path is to map each field here to its initializer/teardown sites in `conn.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.c`
- **Purpose/integration:** Top-level FPGA device manager: detects capability presence, queries load state, prints identity/version info, reserves resources for network-participating FPGA modes, registers EQ notifiers, and triggers health teardown on FPGA error events.
- **Key symbols/deps:** `mlx5_fpga_init()/cleanup()` manage `mdev->fpga`; `mlx5_fpga_device_start()/stop()` coordinate caps query, image status checks, GID reservation, error notifier registration, `conn_device_init()`, and sandbox bypass/reset operations. Error strings and event handlers translate firmware syndromes from `MLX5_EVENT_TYPE_FPGA_ERROR` / `_FPGA_QP_ERROR`.
- **Risks/study notes:** `mlx5_fpga_name()` uses a static buffer for unknown IDs, so it is not reentrant; stop path intentionally skips most work for “lookaside” FPGA IDs; state transitions are lock-protected but teardown is deferred via `mlx5_trigger_health_work()`, so later behavior is handled outside this file.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.h`
- **Purpose/integration:** Compile-time gate and shared definition point for the FPGA subsystem. Under `CONFIG_MLX5_FPGA` it defines `struct mlx5_fpga_device`, log macros, and lifecycle prototypes; otherwise it provides no-op inline stubs.
- **Key symbols/deps:** `struct mlx5_fpga_device` holds notifier blocks, state lock/status, last image selectors, and connection resources (`pdn`, `mkey`, `uar`). Log macros prefix messages with function/line/pid and route through core driver logging.
- **Risks/study notes:** The stubbed `#else` path means all callers must tolerate FPGA APIs compiling away; `state` here is shared with async event handling, so the lock contract in `core.c` matters.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.c`
- **Purpose/integration:** Thin exported SDK shim for in-kernel FPGA clients. It exposes connection creation/send/destroy plus memory read/write and SBU-capability retrieval on top of lower-level `conn.c` and `cmd.c`.
- **Key symbols/deps:** `mlx5_fpga_sbu_conn_*` are straight wrappers; `mlx5_fpga_mem_read_i2c()` / `_write_i2c()` chunk transfers by `MLX5_FPGA_ACCESS_REG_SIZE_MAX` and call `mlx5_fpga_access_reg()`. Only `MLX5_FPGA_ACCESS_TYPE_I2C` is implemented.
- **Risks/study notes:** `mlx5_fpga_mem_read()/write()` return `size` on success, not `0`, despite some header comments saying otherwise; unsupported access types hard-fail with `-EACCES`, so “DONTCARE” is only an alias for I2C here.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.h`
- **Purpose/integration:** External-ish kernel SDK header documenting the Innova FPGA client API: queue sizing, timeout constant, access types, DMA buffer format, connection callbacks, and exported service routines.
- **Key symbols/deps:** Defines `struct mlx5_fpga_dma_entry`, `struct mlx5_fpga_dma_buf` with optional TX completion callback, and `struct mlx5_fpga_conn_attr` with RX callback contract. Prototypes mirror the wrappers in `sdk.c`.
- **Risks/study notes:** The prose says mem read/write return `0` on success, but the implementation returns transferred byte count; client code must treat the actual C behavior as authoritative. The callback contract explicitly allows receive callbacks before `mlx5_fpga_sbu_conn_create()` returns.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.c`
- **Purpose/integration:** Firmware-command backend for the generic flow-steering core. It supplies the `struct mlx5_flow_cmds` vtable used by namespaces/tables/groups/FTEs, plus flow counter, packet reformat, modify-header, match-definer, and root-table programming helpers.
- **Key symbols/deps:** Real implementations (`mlx5_cmd_create_flow_table`, `mlx5_cmd_set_fte`, `mlx5_cmd_modify_header_alloc`, etc.) build IFC command buffers with `MLX5_SET/GET`; stub implementations return success or `-EOPNOTSUPP` for unsupported table types. Notable logic includes shared-FDB root propagation to LAG peers and “extended destination” handling for multi-destination encap uplink/vport cases.
- **Risks/study notes:** `mlx5_cmd_set_fte()` is the ABI-heavy core: it translates software destinations/actions into firmware destination records, counter lists, ASO execution, VLAN push fields, and optional packet reformat/modify-header IDs; mistakes here directly corrupt HW programming. Capability checks are scattered and asymmetric: some paths warn then fail, others silently stub.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.h`
- **Purpose/integration:** Declares the flow-steering command backend interface (`struct mlx5_flow_cmds`) and a small public helper surface for counters, default backend selection, and root/L2 table operations.
- **Key symbols/deps:** The vtable covers flow table/group/FTE lifecycle, root updates, packet reformat, modify header, namespace peer/create/destroy, match definer, and capability discovery. `mlx5_fs_cmd_is_fw_term_table()` is a tiny inline flag check used by higher layers.
- **Risks/study notes:** This header is the seam between generic steering logic (`fs_core.c`) and backend implementations (FW/DR/HWS/stubs). Any added callback must be implemented consistently across all backends.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.c`
- **Purpose/integration:** Main software flow-steering engine. It defines namespace/prio trees for NIC RX/TX, FDB, RDMA, sniffer, port-selection, and per-vport ACL roots; manages flow table/group/FTE/rule lifecycles; resolves chaining/anchor/root-table updates; and exposes public APIs such as `mlx5_create_flow_table()`, `mlx5_add_flow_rules()`, namespace lookup, reformat/header allocation, and steering-mode devlink control.
- **Key symbols/deps:** Core abstractions are `fs_node` trees with refcounted deletion callbacks, rhashtable-backed FTE/group lookup, `struct mlx5_flow_root_namespace` with backend `cmds`, and chain-aware table discovery (`find_next_chained_ft`, `connect_prev_fts`, `update_root_ft_create/destroy`). Auto-grouping, duplicate-match NO_APPEND handling, and next-prio/next-namespace forwarding are all implemented here on top of `fs_cmd.h` backends.
- **Risks/study notes:** This file is concurrency-dense: locks mix `chain_lock`, per-node rwsems, refcounts, mutexes, RCU lookups, and version counters to avoid stale group/FTE races. Study in layers: tree/node lifetime, namespace construction, table chaining, FTE add/delete path, then special cases like auto groups, duplicate rules, and FDB sub-namespace chains.
