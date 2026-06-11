## `sources/bpf-next/drivers/infiniband/hw/mlx5/cq.c`
- Purpose: mlx5 IB completion queue implementation for polling, event delivery, creation/destruction, resize, and software-generated completions.
- Important symbols: `mlx5_ib_poll_cq()` is the main CQ polling entry; `mlx5_poll_one()` decodes hardware CQEs into `ib_wc`; `handle_good_req()` and `handle_responder()` map mlx5 opcodes/CQE fields to RDMA work completions; `mlx5_ib_create_cq()` / `mlx5_ib_create_user_cq()` build kernel/user CQs; `mlx5_ib_resize_cq()` handles CQ resize; `mlx5_ib_generate_wc()` queues synthetic completions.
- Dependencies/config: heavy use of mlx5 core command helpers/macros (`MLX5_SET`, `MLX5_ADDR_OF`, `mlx5_core_create_cq`, `mlx5_cq_arm`), RDMA core types (`ib_cq`, `ib_wc`, `ib_umem`), user doorbell mapping via `mlx5_ib_db_map_user()`, and QP/SRQ state from `qp.h`/`srq.h`.
- Integration role: translates hardware CQ state into the verbs-facing completion model, including send/recv, error CQEs, signature errors, CQ moderation, user memory-backed CQs, and async completion callbacks.
- Risks: many concurrency-sensitive paths (`cq->lock`, resize mutex, ownership bits, memory barriers `rmb/wmb`); radix-tree QP lookup assumes CQ/QP teardown ordering; resize path for kernel CQs copies live CQEs and is easy to regress; signature-error path assumes `sig` lookup succeeds after `xa_load()`.
- Study notes: track three completion sources separately: normal CQEs, software-generated `wc_list`, and device-internal-error flush completions; CQE size can be 64 or 128 and several helpers branch on that; user/kernel CQ setup diverges mainly around UMEM/PAS population and doorbell allocation.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/data_direct.c`
- Purpose: registers a separate PCI “Data Direct” device class and binds/unbinds it to mlx5 IB devices by VUID string.
- Important symbols: global device/registration lists plus `mlx5_data_direct_mutex`; `mlx5_data_direct_ib_reg()` and `_unreg()` track mlx5 IB consumers; `mlx5_data_direct_probe()` initializes PCI device, DMA mask, atomics, VPD VUID; `mlx5_data_direct_dev_reg()` / `_unreg()` perform matching and bind callbacks.
- Dependencies/config: PCI core, VPD parsing (`pci_vpd_alloc`, `pci_vpd_find_ro_info_keyword`), DMA mask setup, and external bind hooks `mlx5_ib_data_direct_bind()` / `_unbind()` defined elsewhere.
- Integration role: acts as a rendezvous layer between an auxiliary PCI function and one or more mlx5 IB devices using persistent registration lists.
- Risks: string handling uses `strcpy(reg->vuid, vuid)` into a fixed-size buffer, safe only if callers guarantee bounded VUID length; global list model depends on correct register/unregister pairing; bind/unbind happen under a global mutex, so callbacks must not recurse into this registry unexpectedly.
- Study notes: matching key is raw VUID text from PCI VPD `"VU"` keyword; probe tolerates failure to enable PCI atomics and only logs debug noise.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/data_direct.h`
- Purpose: header for the Data Direct binding layer.
- Important symbols: `struct mlx5_data_direct_dev` carries `device`, `pdev`, `vuid`, and list linkage; exported entry points are `mlx5_data_direct_ib_reg/unreg()` and PCI driver register/unregister wrappers.
- Dependencies/config: forward-declares `struct mlx5_ib_dev`; depends on Linux `device`, `pci_dev`, and `list_head` from included transitive headers.
- Integration role: minimal ABI between core mlx5 IB code and the auxiliary data-direct PCI driver.
- Risks: interface is intentionally thin; lifetime rules for `vuid` and bind callbacks are implicit rather than documented here.
- Study notes: no feature flags or inline helpers; all policy lives in `data_direct.c`.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/devx.c`
- Purpose: implements DEVX user ABI for direct mlx5 command/object access, UMEM registration, async command/event FDs, and event subscription/dispatch.
- Important symbols: `mlx5_ib_devx_create/destroy()` manage hardware user contexts (UIDs); `UVERBS_HANDLER(...)` blocks implement DEVX ioctls; `devx_obj_build_destroy_cmd()` synthesizes destroy mailboxes for created objects; `devx_is_obj_create/modify/query_cmd()` and `devx_is_valid_obj_id()` enforce command/object matching; `devx_event_notifier()` and subscription XArrays deliver async hardware events.
- Dependencies/config: rdma uverbs named ioctl framework, mlx5 command mailbox ABI/macros, xarray/RCU/list/eventfd infrastructure, async command context, and optional ODP support for indirect mkeys.
- Integration role: this is the verbs-side policy/safety layer for raw firmware objects, exposing command passthrough while tagging commands with per-context UID, tracking object lifetime, and integrating async notifications into FD-based userspace APIs.
- Risks: large security surface; correctness depends on exhaustive opcode classification and destroy-command synthesis; object identity is encoded from opcode plus object id, so mismatches here break authorization; async/event cleanup mixes mutex, spinlock, RCU, and uobject refs; some paths intentionally allow `-EREMOTEIO` while still copying FW output.
- Study notes: special-cases exist for CQ and DCT creation because they need kernel callbacks/core object wrappers; whitelist/general command handling is separate from tracked DEVX objects; UMEM registration chooses page size from bitmap constraints and populates PAS/MTT directly; hardware cleanup on ufile teardown only asynchronously destroys QP-type DEVX objects.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/devx.h`
- Purpose: DEVX header exposing the core object wrapper and feature-gated entry points.
- Important symbols: `struct devx_obj` stores owning `mlx5_ib_dev`, encoded `obj_id`, synthesized destroy inbox, flags, and a union for indirect mkey/DCT/CQ-specific state; `MLX5_MAX_DESTROY_INBOX_SIZE_DW` sizes the embedded destroy buffer from `delete_fte_in`.
- Dependencies/config: gated by `CONFIG_INFINIBAND_USER_ACCESS`; stubs return `-EOPNOTSUPP` or no-op when user access is disabled.
- Integration role: shared state container between DEVX command paths and cleanup/event logic in `devx.c`.
- Risks: union content is flag-driven; callers must respect `flags` to interpret the stored state correctly.
- Study notes: embedded destroy mailbox is a key design choice, letting generic cleanup replay a prebuilt destroy command without reconstructing context later.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dm.c`
- Purpose: implements mlx5 device-memory allocation/deallocation for MEMIC and software ICM, plus userspace mmap metadata and operation-address mapping.
- Important symbols: `mlx5_cmd_alloc_memic()` / `mlx5_cmd_dealloc_memic()` manage MEMIC ranges backed by a bitmap; `mlx5_ib_alloc_dm()` dispatches by UAPI DM type; `handle_alloc_dm_memic()` and `handle_alloc_dm_sw_icm()` implement the two allocation families; `mlx5_ib_dm_mmap_free()` finalizes mmap-backed lifetimes; `MLX5_IB_METHOD_DM_MAP_OP_ADDR` exposes per-operation MEMIC MMIO addresses.
- Dependencies/config: rdma uverbs std types, mlx5 device-memory capabilities (`MLX5_CAP_DEV_MEM`), mmap-entry helpers, xarray for MEMIC op mappings, and privileged capability checks for SW ICM types.
- Integration role: bridges verbs `ib_dm` objects to mlx5-specific hardware memory regions and exposes mapping information userspace needs to access them.
- Risks: MEMIC allocation is split between software bitmap reservation and FW allocation, so failure unwinding matters; MEMIC op mappings hold a `kref` to the parent DM and depend on mmap teardown order; SW ICM allocation is capability-gated and tied to `devx_uid`.
- Study notes: MEMIC sizes are rounded to hardware granularity, while SW ICM sizes are rounded up to block size and power-of-two; query support is MEMIC-only.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dm.h`
- Purpose: header for mlx5 device-memory objects and helpers.
- Important symbols: `struct mlx5_ib_dm` is the common base (`ib_dm`, type, device address, size); `struct mlx5_ib_dm_memic` adds mmap entry, op xarray, mutex, refcount, requested length; `struct mlx5_ib_dm_icm` adds `obj_id`; inline `to_mdm()/to_memic()/to_icm()` cast helpers.
- Dependencies/config: includes `mlx5_ib.h`; exports `mlx5_ib_dev_dm_ops`, `mlx5_ib_dm_defs`, allocation/mmap-free helpers, and MEMIC deallocation helpers.
- Integration role: shared layout contract between verbs hooks, mmap cleanup, and DM allocation logic.
- Risks: MEMIC and ICM share the same base but have different teardown rules; callers must branch on `type`.
- Study notes: `req_length` preserves original user length separately from rounded hardware allocation size.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dmah.c`
- Purpose: implements DMA hint (`ib_dmah`) allocation/deallocation for mlx5, mainly around PCIe TPH steering-tag index allocation.
- Important symbols: `mlx5_ib_alloc_dmah()` validates required fields and allocates `st_index` via `mlx5_st_alloc_index()` when CPU/memory-type steering data is provided; `mlx5_ib_dealloc_dmah()` releases the steering-tag index.
- Dependencies/config: `linux/pci-tph.h`, `ib_dmah` valid-field bits, and mlx5 steering-tag allocator helpers.
- Integration role: verbs device-ops glue for programming DMA hints that later consumers can associate with DMA traffic.
- Risks: PH is mandatory and ST data must be fully specified or absent; deallocation only occurs if CPU ID was part of valid fields.
- Study notes: this file is intentionally small; policy is mostly field validation plus delegation to core steering-tag allocators.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dmah.h`
- Purpose: header for mlx5 DMA hint objects.
- Important symbols: `struct mlx5_ib_dmah` extends `ib_dmah` with `st_index`; `to_mdmah()` provides container conversion; exports `mlx5_ib_dev_dmah_ops`.
- Dependencies/config: includes `mlx5_ib.h`.
- Integration role: minimal shared type definition for `dmah.c` and device-op registration.
- Risks: none beyond ordinary lifetime coupling to `ib_dmah`.
- Study notes: no UAPI definitions here; only in-kernel extension state.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/doorbell.c`
- Purpose: user doorbell page pinning/cache for mlx5 objects that need user-provided doorbell records.
- Important symbols: `struct mlx5_ib_user_db_page` caches one pinned page per `(mm, page-aligned VA)` with refcount; `mlx5_ib_db_map_user()` reuses or pins a page and computes DMA address plus page offset; `mlx5_ib_db_unmap_user()` drops refs and releases UMEM/MM when last user goes away.
- Dependencies/config: `ib_umem_get/release`, `sg_dma_address`, current task `mm`, and `context->db_page_mutex/db_page_list`.
- Integration role: shared utility used by user CQ/QP-like object creation to translate a userspace doorbell record VA into a DMA-mapped address usable by hardware.
- Risks: caching is per-ucontext but keyed with `current->mm`, so call context matters; only a single page is pinned, so callers must ensure the doorbell record stays within one page.
- Study notes: this is a small but important performance/lifetime helper; repeated mappings to the same page avoid repeated UMEM setup.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/fs.c`
- Purpose: mlx5 flow-steering implementation for classic verbs flows and mlx5-specific raw flow matcher/action APIs, including counters and steering anchors.
- Important symbols: `parse_flow_attr()` translates `ib_flow_spec` into mlx5 match structures; `get_flow_table()` / `_get_flow_table()` lazily create per-priority flow tables in multiple namespaces; `mlx5_ib_create_flow()` handles classic flow creation; `raw_fs_rule_add()` plus `MLX5_IB_METHOD_CREATE_FLOW` handle matcher-based raw flow API; `mlx5_ib_fs_add_op_fc()` and friends manage optional-counter flow rules; steering-anchor helpers create unmanaged helper tables/rules for shared FT references.
- Dependencies/config: RDMA uverbs flow APIs, mlx5 flow-table namespaces/helpers, eswitch/representor support, DEVX objects as destinations/counters, flow action allocators for modify-header and packet-reformat, and many capability bits (`MLX5_CAP_FLOWTABLE*`, advanced RDMA caps, shared-object support).
- Integration role: central policy layer mapping RDMA flow abstractions and mlx5 direct steering abstractions onto firmware flow tables/rules across NIC RX/TX, FDB, RDMA RX/TX, and RDMA transport namespaces.
- Risks: capability gating is dense and namespace-specific; destination validation differs by namespace and can be security-sensitive; counter/per-QP sharing logic spans multiple tables and xarrays; anchor lifetime is intentionally longer than user object lifetime, so cleanup behavior is non-obvious.
- Study notes: there are effectively two APIs here: legacy `ib_flow_attr` flows and newer matcher/action/raw flows; multicast handling affects table priority choice; some flow actions use `IB_FLOW_ACTION_UNSPECIFIED` with mlx5-private subtypes for modify-header/decap/reformat.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/fs.h`
- Purpose: flow-steering header with init and cleanup entry points.
- Important symbols: `mlx5_ib_fs_init()` allocates and initializes `flow_db`; inline `mlx5_ib_fs_cleanup()` frees transport-priority arrays and flow DB after `mlx5_ib_fs_cleanup_anchor()`.
- Dependencies/config: includes `mlx5_ib.h`; cleanup comments document special steering-anchor lifetime behavior.
- Integration role: small lifecycle wrapper around the much larger `fs.c` implementation.
- Risks: cleanup assumes anchor resources must survive ordinary anchor object destruction and are only fully removed when the RDMA device is torn down.
- Study notes: the inline cleanup comment is important for understanding why anchor-related tables are not destroyed during normal user object teardown.
