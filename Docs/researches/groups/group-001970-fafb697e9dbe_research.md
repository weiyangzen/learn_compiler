## `sources/bpf-next/drivers/infiniband/core/uverbs_ioctl.c`
- Purpose: ioctl-side marshalling/runtime for modern `RDMA_VERBS_IOCTL`; parses user attrs into a `uverbs_attr_bundle`, resolves object handles/FDs, invokes the selected ioctl method, and finalizes or aborts per-call resources.
- Important symbols: `struct bundle_priv` is the per-call working set; `_uverbs_alloc()` is the syscall-lifetime allocator; `uapi_compute_bundle_size()` precomputes stack vs heap bundle storage; `ib_uverbs_ioctl()` validates the ioctl header and enters SRCU; `ib_uverbs_run_method()` performs attr parsing, mandatory-bit checks, handler dispatch, and destroy-object special handling.
- Dependencies/config: relies on radix-tree encoded UAPI metadata from `uverbs_uapi.c`, `rdma_user_ioctl.h` key encoding, `srcu_dereference()` against `device->disassociate_srcu`, and many helper paths in `rdma_core.h`/`uverbs.h` such as `uverbs_get_uobject_from_file()`, `uverbs_finalize_object()`, and `uobj_destroy()`.
- Integration role: this is the generic executor for all named ioctl methods declared in the standard-type files; it bridges kernel UAPI descriptions to concrete driver callbacks and core object lifecycle.
- Risks: ABI compatibility is intentionally strict on trailing nonzero bytes (`zero_trailing`); duplicate attrs, unsupported mandatory attrs, size mismatches, and reserved-bit misuse all hard-fail; cleanup correctness depends on bitmap bookkeeping (`uobj_finalize`, `spec_finalize`, `uobj_hw_obj_valid`) and is easy to break if new attr/object kinds are added.
- Study notes: pay attention to `UVERBS_ATTR_TYPE_IDRS_ARRAY`, `destroy_bkey` handling, and `uverbs_fill_udata()`/`uverbs_copy_to*()` helpers, since many standard object handlers rely on these semantics rather than touching user memory directly.

## `sources/bpf-next/drivers/infiniband/core/uverbs_main.c`
- Purpose: top-level character-device implementation for `/dev/infiniband/uverbs*`; handles module init/exit, device registration, open/close, legacy `write()` verbs path, ioctl dispatch, event FDs, and mmap/disassociation mechanics.
- Important symbols: `ib_uverbs_open()`/`ib_uverbs_close()` manage `ib_uverbs_file`; `ib_uverbs_write()` runs legacy write and write_ex handlers using `uverbs_api_write_method`; `ib_uverbs_event_read()` and related `*_poll`/`*_fasync` functions service async/completion event queues; `rdma_user_mmap_disassociate()` and `uverbs_user_mmap_disassociate()` revoke user mmaps safely.
- Dependencies/config: depends on `ib_client` registration, `cdev_device_add()`, `srcu` for device disassociation, per-file locking (`ucontext_lock`, `umap_lock`, `disassociation_lock`, `hw_destroy_rwsem`), and driver ops like `alloc_ucontext`, `mmap`, `query_ucontext`, `destroy_*`.
- Integration role: this is the lifetime/transport shell around the uverbs API tree. `uverbs_fops` and `uverbs_mmap_fops` expose both legacy write-based verbs and new ioctl-based verbs to userspace, while sysfs/class plumbing publishes device nodes and ABI version.
- Risks: complex teardown ordering around device removal, open files, mmaps, async event delivery, and module refs; `ib_uverbs_write()` contains legacy ABI compatibility special-casing and mixed core/provider udata slicing that is easy to regress.
- Study notes: read this alongside `uverbs_uapi.c` and `uverbs_ioctl.c`: `write()` serves old command-number APIs, ioctl serves attr-based APIs, and both share `uverbs_attr_bundle`/driver udata patterns.

## `sources/bpf-next/drivers/infiniband/core/uverbs_marshall.c`
- Purpose: marshals kernel RDMA addressing/path/QP state structures into legacy userspace verb response structs.
- Important symbols: `rdma_ah_conv_opa_to_ib()` converts OPA AH attrs to IB-compatible form; `ib_copy_ah_attr_to_user()` and `ib_copy_qp_attr_to_user()` populate userspace-visible structs; `ib_copy_path_rec_to_user()` handles OPA-to-IB path record conversion.
- Dependencies/config: uses `rdma_ah_*` accessors, `ib_query_port()`, `OPA_MAKE_ID`, `sa_convert_path_opa_to_ib()`, and old UAPI structs from `rdma/ib_marshall.h`.
- Integration role: compatibility layer for legacy write-path commands and/or older userspace ABI structs that expect IB-format fields even when the device/path is OPA.
- Risks: conversion behavior is lossy by design; on query-port failure OPA AH conversion falls back to a default subnet prefix and returns `-EINVAL`; userspace struct layout assumptions are ABI-sensitive.
- Study notes: this file is mostly pure data translation; useful when tracing how kernel-native `rdma_ah_attr` / `sa_path_rec` become stable userspace binary layouts.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types.c`
- Purpose: declares several core standard uverbs objects and their destroy methods, plus shared free/destroy helpers for common object types.
- Important symbols: `uverbs_free_ah/flow/mw/rwq_ind_tbl/xrcd/pd()` implement object-specific destruction and reference/usecount checks; `ib_uverbs_free_event_queue()` closes and drains event queues; `DECLARE_UVERBS_NAMED_OBJECT/METHOD_*` macros define object trees; `uverbs_def_obj_intf[]` exports them into the global UAPI definition chain.
- Dependencies/config: depends on driver ops like `destroy_flow`, `destroy_rwq_ind_table`, `dealloc_xrcd`, `dealloc_pd`, plus type/class allocation macros from `rdma/uverbs_std_types.h`.
- Integration role: supplies reusable “standard object” definitions consumed by `uverbs_uapi.c` when building the per-device parse tree.
- Risks: many frees rely on external refcounts (`usecnt`, `refcnt`) and return `-EBUSY`; event queue teardown assumes producers stop once `is_closed` is set.
- Study notes: the macro declarations are the key artifact here; the helpers mostly exist to bind generic UAPI object declarations to concrete destroy semantics.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_async_fd.c`
- Purpose: defines the async-event FD object type and its allocation/release behavior.
- Important symbols: `UVERBS_HANDLER(UVERBS_METHOD_ASYNC_EVENT_ALLOC)` initializes the event file after FD object creation; `uverbs_async_event_destroy_uobj()` unregisters the event handler and injects `IB_EVENT_DEVICE_FATAL` on driver removal; `uverbs_async_event_release()` delays queue cleanup until FD release so fatal-device events can still be observed.
- Dependencies/config: uses `ib_uverbs_init_async_event_file()`, `ib_unregister_event_handler()`, and `uverbs_async_event_fops` from `uverbs_main.c`.
- Integration role: provides the async event FD object used by CQ/QP/SRQ/WQ creation paths when userspace wants asynchronous event delivery.
- Risks: lifetime is intentionally unusual: queue cleanup is deferred to `release()`, not just uobject destroy, to preserve final fatal-event semantics.
- Study notes: important for understanding why many object create handlers store `event_file` references and why disassociation paths still try to signal `IB_EVENT_DEVICE_FATAL`.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_counters.c`
- Purpose: exposes counter-object create/read/destroy uverbs methods.
- Important symbols: `uverbs_free_counters()` enforces `usecnt == 0`; `UVERBS_METHOD_COUNTERS_CREATE` allocates `ib_counters` and calls `ops.create_counters`; `UVERBS_METHOD_COUNTERS_READ` parses flags, sizes a `u64` output buffer, calls `ops.read_counters`, then copies results back.
- Dependencies/config: depends on `ib_device` ops `create_counters`, `read_counters`, `destroy_counters`; allowed read flag mask is `IB_UVERBS_READ_COUNTERS_PREFER_CACHED`.
- Integration role: standard object tree for devices implementing hardware/software counters.
- Risks: read path rejects reads when `usecnt == 0`, so object semantics assume something external pins the counter before use; output element count is derived from user buffer length, so ABI consumers must size buffers correctly.
- Study notes: a compact example of the standard uverbs pattern: validate capability, allocate kernel object, call driver op, then respond via `uverbs_copy_to()`.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_cq.c`
- Purpose: implements CQ create/destroy ioctl methods, including completion-channel binding, async-event binding, and optional user memory / dma-buf backed CQ buffers.
- Important symbols: `uverbs_free_cq()` destroys the CQ then releases completion/async event state; `UVERBS_METHOD_CQ_CREATE` parses `cqe`, `comp_vector`, flags, optional completion channel/event FD, and optional `BUFFER_VA` or `BUFFER_FD+OFFSET+LENGTH`; it calls either `create_user_cq` or `create_cq`; `UVERBS_METHOD_CQ_DESTROY` returns event counters.
- Dependencies/config: depends on device ops `create_cq`/`create_user_cq`/`destroy_cq`, `ib_umem_get()`, `ib_umem_dmabuf_get_pinned()`, `rdma_restrack`, and `ib_uverbs_comp_handler` / `ib_uverbs_cq_event_handler`.
- Integration role: one of the central queueing object implementations; QP/WQ/SRQ paths later consume CQ objects by handle.
- Risks: mutually exclusive buffer modes are strictly enforced; completion channel refcounting and async event file refcounting must unwind correctly on every error path; the comment notes legacy drivers may overwrite `cq->umem`, so ownership assumptions are delicate.
- Study notes: this file shows how optional modern attributes are layered onto a legacy object while keeping old driver hooks working.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_device.c`
- Purpose: defines global “device” methods: get/query context, query port/speed/GID data, enumerate open handles, and bridge legacy write commands through ioctl marshalling.
- Important symbols: `UVERBS_METHOD_INVOKE_WRITE` wraps any write/write_ex handler behind ioctl attrs; `UVERBS_METHOD_INFO_HANDLES` lists object IDs in a file’s `uobjects` list; `copy_port_attr_to_resp()` populates legacy-compatible query-port response fields; `GET_CONTEXT` allocates and initializes an `ib_ucontext`; `QUERY_GID_TABLE` and `QUERY_GID_ENTRY` handle variable-size table/entry copies.
- Dependencies/config: uses `uapi_get_method()`, `ib_query_port()`, `rdma_query_gid_table()`, `rdma_get_gid_attr()`, `rdma_is_grh_required()`, `rdma_cap_opa_ah()`, and ucontext allocation helpers.
- Integration role: the global object root for context establishment and device introspection; also the compatibility bridge that lets ioctl drive old write handlers.
- Risks: handle enumeration is snapshot-style under a spinlock and truncates to output buffer size; variable `entry_size` GID table copying must preserve zero-fill semantics; `GET_CONTEXT` partially publishes support bits before actual context init, so callers must still handle later failures.
- Study notes: this file is the best place to see how the new ioctl framework coexists with legacy write ABI without duplicating driver handlers.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dm.c`
- Purpose: standard object definition for device memory (`ib_dm`) allocation and free.
- Important symbols: `uverbs_free_dm()` checks `dm->usecnt` then calls `ops.dealloc_dm`; `UVERBS_METHOD_DM_ALLOC` parses `length` and `alignment`, calls `ops.alloc_dm`, and initializes the new uobject binding.
- Dependencies/config: requires `ib_dev->ops.alloc_dm` and `dealloc_dm`.
- Integration role: provides DM handles later consumable by MR registration (`REG_DM_MR`) and potentially driver-specific paths.
- Risks: no extra validation beyond what the driver does; correct usecount maintenance elsewhere is required to prevent premature free.
- Study notes: small file, but it establishes one leg of the DM -> MR object relationship used in `uverbs_std_types_mr.c`.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmabuf.c`
- Purpose: exports RDMA mmap-backed memory as a `dma_buf` FD object and manages revoke/unmap synchronization.
- Important symbols: `uverbs_dmabuf_ops` implements `attach/map/unmap/release`; `UVERBS_METHOD_DMABUF_ALLOC` resolves a userspace `pgoff` to an `rdma_user_mmap_entry`, asks the driver for PFNs/provider, exports a `dma_buf`, and links it onto `mmap_entry->dmabufs`; `uverbs_dmabuf_fd_destroy_uobj()` revokes mappings, waits for in-flight DMA mappings to drain, and drops the mmap-entry ref.
- Dependencies/config: depends on Linux dma-buf APIs, `dma_resv`, `pci-p2pdma`, and driver ops `pgoff_to_mmap_entry` and `mmap_get_pfns`; imports the `DMA_BUF` namespace.
- Integration role: adds a new FD-based uverbs object for sharing mmap-backed RDMA memory into external dma-buf consumers.
- Risks: this is highly synchronization-sensitive; revoke state, dma-resv locking, kref/completion-based drain, and the release path’s special case for aborted FD allocation all need to stay consistent. Also, `attach` only allows peer-to-peer attachments.
- Study notes: this is one of the newer and more ABI/tooling-relevant pieces in the subset; study alongside mmap/disassociation logic in `uverbs_main.c`.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmah.c`
- Purpose: standard object type for DMA handle (`ib_dmah`) allocation/free with optional CPU affinity and TPH metadata.
- Important symbols: `uverbs_free_dmah()` calls `ops.dealloc_dmah` and removes restrack state; `UVERBS_METHOD_DMAH_ALLOC` parses optional `CPU_ID`, enum `TPH_MEM_TYPE`, and `PH`, validates them, then calls `ops.alloc_dmah`; `uverbs_dmah_mem_type[]` is the enum spec backing `UVERBS_ATTR_ENUM_IN`.
- Dependencies/config: requires device ops `alloc_dmah` and `dealloc_dmah`; uses `cpumask_test_cpu()` against `current->cpus_ptr`; restrack is enabled for the object.
- Integration role: provides an optional handle that can be attached to MR registration to carry DMA placement/hinting metadata.
- Risks: optional field semantics are encoded through `valid_fields`; bad enum/spec mismatches or future extension mistakes could break ABI discovery. CPU permission is checked against current affinity mask, not broader policy.
- Study notes: this is another newer object. The enum attr shows how ioctl UAPI encodes feature-selection without inline numeric payload.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_flow_action.c`
- Purpose: minimal standard object definition for flow-action destroy.
- Important symbols: `uverbs_free_flow_action()` rejects destruction if `usecnt` is nonzero, then calls `ops.destroy_flow_action`; the file declares only `UVERBS_METHOD_FLOW_ACTION_DESTROY` and `UVERBS_OBJECT_FLOW_ACTION`.
- Dependencies/config: requires `destroy_flow_action` support.
- Integration role: lets drivers expose flow-action handles while reusing common destroy semantics.
- Risks: very thin wrapper; correctness is mostly delegated to external flow-action creation paths and usecount management not shown here.
- Study notes: useful mainly as a macro/UAPI declaration example rather than for control-flow complexity.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_mr.c`
- Purpose: implements MR-related standard methods: advise MR, register regular MR, register dma-buf MR, register DM-backed MR, query MR, and destroy MR.
- Important symbols: `uverbs_free_mr()` calls `ib_dereg_mr_user`; `ADVISE_MR` parses advice/flags and an allocated SGE array; `DM_MR_REG` validates zero-based access and DM bounds; `REG_DMABUF_MR` registers from a dma-buf FD; `REG_MR` multiplexes normal userspace VA registration vs dma-buf registration and optional DMAH association; `QUERY_MR` copies back keys/length/IOVA.
- Dependencies/config: depends on driver ops `advise_mr`, `reg_dm_mr`, `reg_user_mr_dmabuf`, `reg_user_mr`, plus `ib_check_mr_access()`, `rdma_restrack`, PD/DM/DMAH object relations, and access-flag masks like `IB_ACCESS_SUPPORTED`.
- Integration role: central memory-registration layer tying PDs, DMs, dma-bufs, and optional DMAH hints into driver MR creation APIs.
- Risks: page-offset equality checks between `addr`/`fd_offset` and `iova` are strict; valid access flags differ between normal and dma-buf modes; object usecounts on PD/DM/DMAH must stay balanced across all destroy/error paths.
- Study notes: this file is the richest place to study evolving memory-registration ABI in the new ioctl framework, especially the coexistence of classic user VA MR and dma-buf-backed MR.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_qp.c`
- Purpose: QP create/destroy implementation with support for several QP types, RWQ indirection tables, SRQ/XRCD relations, async events, and capability negotiation.
- Important symbols: `uverbs_free_qp()` handles mcast cleanup rules, destroys the QP, drops XRCD refs, and releases async-event state; `check_creation_flags()` constrains allowed flag/QP-type combinations; `set_caps()` copies capability fields in either direction; `UVERBS_METHOD_QP_CREATE` validates attr combinations per QP type and calls `ib_create_qp_user`; `QP_DESTROY` returns async event counts.
- Dependencies/config: consumes PD/CQ/SRQ/RWQ_IND_TBL/XRCD/ASYNC_EVENT objects, uses raw-packet capability checks via `rdma_uattrs_has_raw_cap()`, and depends on driver destroy/create QP support through `ib_create_qp_user`.
- Integration role: one of the main object builders in the uverbs graph, connecting queues, protection domains, receive queues, and event delivery.
- Risks: attr-combination matrix is complex and type-specific; XRC target vs initiator behavior differs substantially; create flags contain a uverbs-only `SQ_SIG_ALL` bit that must be stripped before entering driver code.
- Study notes: if studying object dependency rules in this subsystem, this file is the best example of how the attr framework encodes mutually exclusive and conditional handle relationships.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_srq.c`
- Purpose: SRQ create/destroy implementation for basic, XRC, and tag-matching SRQs.
- Important symbols: `uverbs_free_srq()` destroys SRQ, conditionally drops XRCD refs, and releases async-event state; `UVERBS_METHOD_SRQ_CREATE` parses limits, user handle, SRQ type, optional CQ/XRCD/tag-count attrs, binds an async event FD, and calls `ib_create_srq_user`; `SRQ_DESTROY` returns event count.
- Dependencies/config: depends on PD and optional CQ/XRCD/ASYNC_EVENT objects; uses `ib_srq_has_cq()` and device support behind `ib_create_srq_user`.
- Integration role: provides receive-queue sharing objects consumed by QP creation.
- Risks: type-specific attr requirements are strict; XRC paths manually maintain `uxrcd->refcnt`; unwind logic must release event-file refs and XRCD refs consistently.
- Study notes: smaller than QP creation but structurally similar; good file for understanding how uverbs encodes sum-type creation APIs.

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_wq.c`
- Purpose: work-queue create/destroy implementation, currently restricted here to receive WQs.
- Important symbols: `uverbs_free_wq()` destroys the WQ and releases async-event state; `UVERBS_METHOD_WQ_CREATE` parses flags, sizes, user handle, type, optional CQ/event FD, calls `ops.create_wq`, initializes backpointers/usecounts, and returns negotiated limits and WQ number; `WQ_DESTROY` returns event count.
- Dependencies/config: depends on PD/CQ/ASYNC_EVENT objects and device `create_wq`/`destroy_wq` support; accepted flag mask includes CVLAN stripping, scatter FCS, delay drop, and PCI write end padding.
- Integration role: standard object tree for WQs, which can participate in more advanced receive-side steering / indirection setups.
- Risks: only `IB_WQT_RQ` is accepted; CQ is declared optional at the UAPI level, so driver expectations matter; manual refcounting on PD/CQ must align with destroy behavior elsewhere.
- Study notes: pairs naturally with CQ and QP files when mapping queueing object relationships.

## `sources/bpf-next/drivers/infiniband/core/uverbs_uapi.c`
- Purpose: builds, finalizes, disables, and tears down the per-device uverbs API radix tree that both legacy write and modern ioctl paths consult.
- Important symbols: `uapi_add_elm()` / `uapi_add_get_elm()` manage radix insert-or-lookup; `uapi_merge_def()` recursively consumes `uapi_definition` chains; `uapi_merge_obj_tree()` and `uapi_merge_method()` instantiate object/method/attr nodes; `uapi_finalize_ioctl_method()` computes mandatory bitmaps, `destroy_bkey`, `has_udata`, and bundle sizing; `uapi_finalize_disable()` prunes unsupported objects/methods based on device ops and object dependencies; `uverbs_alloc_api()` assembles core plus driver definitions.
- Dependencies/config: depends on key encoding from `rdma_user_ioctl.h`, radix trees, RCU/SRCU, and the standard object definition arrays such as `uverbs_def_obj_*` from the other files.
- Integration role: this is the metadata compiler for the whole subsystem. It turns macro-declared object trees into a searchable runtime parse tree used by `ib_uverbs_write()` and `ib_uverbs_ioctl()`.
- Risks: correctness hinges on key encoding invariants, single NEW/DESTROY object assumptions per ioctl method, and precise disable/prune logic. Driver-provided enum attr definitions can point into module rodata, which is why disassociation explicitly NULLs those pointers.
- Study notes: this file explains the architecture. Read it to understand why standard-type files are mostly macro declarations plus a few handlers: the real “parser” is generated here at runtime from those definitions.
