## `sources/bpf-next/drivers/infiniband/core/ucma.c`
Purpose: userspace RDMA CM endpoint for `/dev/infiniband/rdma_cm`. It translates `RDMA_USER_CM_CMD_*` write commands into `rdma_cm` operations, maintains per-fd CM contexts, queues async CM events, and exposes ABI/version/sysctl state.

Important symbols/configuration:
- `max_backlog` plus `ucma_ctl_table`: runtime sysctl `net/rdma_ucm/max_backlog`.
- `struct ucma_file`: per-open state with `ctx_list`, `event_list`, `poll_wait`, and `mut`.
- `struct ucma_context`: CM object wrapper with xarray ID, refcount/completion, `rdma_cm_id *cm_id`, backlog, multicast list, and deferred `close_work`.
- `ctx_table` / `multicast_table`: global xarrays for userspace-visible IDs.
- `ucma_cmd_table[]`: ABI dispatch table from `rdma_ucm_cmd_hdr.cmd` to handlers.
- `ucma_misc`, `abi_version_show()`, `rdma_cma_client`: device registration and netlink ABI reporting.

Dependencies:
- Core RDMA CM APIs: `rdma_create_user_id`, `rdma_bind_addr`, `rdma_resolve_*`, `rdma_connect_ece`, `rdma_accept_ece`, `rdma_join_multicast`, `rdma_destroy_id`.
- IB/RDMA marshalling helpers: `ib_copy_ah_attr_to_user`, `ib_copy_path_rec_to_user`, `ib_sa_pack_path`, `rdma_read_gids`, `rdma_get_service_id`.
- Kernel lifetime/sync primitives: xarray, workqueues, wait queues, refcount, `rdma_lock_handler()`.

Integration role:
- Connects userspace librdmacm-style commands to kernel `rdma_cm_id` state machines.
- Converts kernel CM events into `rdma_ucm_event_resp` records delivered via `get_event` and `poll`.
- Supports fd migration (`ucma_migrate_id`) and multicast membership objects layered on top of CM contexts.

Risks:
- Concurrency is the core hazard: xarray visibility, `ctx->file` migration, delayed `close_work`, and handler locking must align or events can target stale file state.
- Many ABI handlers accept variable-sized legacy/newer inputs; truncation/compat paths (`reserved`, `ece`, old 32-bit event layout) are easy to regress.
- Cleanup paths are subtle: `XA_ZERO_ENTRY` marks hidden/destroying contexts; connect-request child contexts must be removed without leaking backlog or events.
- `ucma_close()` deliberately relies on release semantics instead of broad locking; changes here need careful event-handler reasoning.

Study notes:
- `ucma_destroy_private_ctx()` is the lifetime centerpiece; read it together with `ucma_close_id()`, `ucma_cleanup_ctx_events()`, and `ucma_event_handler()`.
- `ucma_accept()` shows why `ctx->uid` is set under `rdma_lock_handler()`: userspace visibility must be atomic with event generation.
- Query helpers split route/address/GID/service ABI shaping from CM operations; useful for understanding RDMA CM userspace object model.

## `sources/bpf-next/drivers/infiniband/core/ud_header.c`
Purpose: packing and initialization helpers for Unreliable Datagram wire headers across IB, RoCE/Ethernet, VLAN, IPv4, IPv6/GRH, UDP, BTH, and DETH layouts.

Important symbols/configuration:
- `STRUCT_FIELD(...)` and the static `ib_field` tables (`lrh_table`, `eth_table`, `vlan_table`, `ip4_table`, `udp_table`, `grh_table`, `bth_table`, `deth_table`) define bit/word packing schemas for `ib_pack()`.
- `ib_ud_ip4_csum()`: computes IPv4 checksum from unpacked header fields.
- `ib_ud_header_init()`: derives lengths, next-header values, opcode, padding, and presence flags from payload/header options.
- `ib_ud_header_pack()`: serializes the selected headers into a contiguous wire buffer and returns byte length.

Dependencies:
- `rdma/ib_pack.h` packing ABI.
- Protocol constants from Ethernet/IP and IB header size macros like `IB_LRH_BYTES`, `IB_GRH_BYTES`, `IB_BTH_BYTES`.

Integration role:
- Shared serialization utility for code that needs to construct UD packets in exact wire format without open-coding bit layouts.
- Encodes mixed transport cases: pure IB LRH/GRH, RoCE-style Ethernet/VLAN/IP/UDP, and immediate-data variants.

Risks:
- Header combinations are validated only lightly; e.g. UDP without IP is rejected, but callers still control many semantic fields afterward.
- Length fields intentionally include ICRC/padding in specific ways; changing those calculations risks wire incompatibility.
- `grh_present = grh_present && !ip_version` means IPv6-over-IP and GRH are mutually normalized; callers must understand that collapse.

Study notes:
- The static `ib_field` tables are the real ABI contract here; they map unpacked structs to wire offsets bit-by-bit.
- `ib_ud_header_init()` is mostly policy/defaulting, while `ib_ud_header_pack()` is pure serialization.

## `sources/bpf-next/drivers/infiniband/core/umem.c`
Purpose: pinning and DMA-mapping ordinary userspace memory for RDMA MRs, plus helper logic for page-size selection and copying back out of an `ib_umem`.

Important symbols/configuration:
- `__ib_umem_release()`: unmaps DMA, unpins pages, optionally dirties writable pages, and frees the append SG table.
- `ib_umem_find_best_pgsz()`: chooses the largest compatible hardware page size from a bitmap by analyzing VA/PA alignment and SG discontinuities.
- `ib_umem_get()`: validates address/size, enforces `RLIMIT_MEMLOCK`, pins pages with `pin_user_pages_fast()`, builds SG append tables, and DMA maps them.
- `ib_umem_release()`: dispatches release for plain, dma-buf, or ODP umems.
- `ib_umem_copy_from()`: SG-buffer copy helper with bounds checking.

Dependencies:
- MM/GUP APIs, DMA mapping APIs, SG append-table helpers.
- `ib_umem_num_pages()`, `ib_access_writable()`, `ib_dma_*`, and ODP/dmabuf helpers from RDMA core.

Integration role:
- Base implementation behind user MR registration for non-ODP, non-dmabuf memory.
- Supplies SG/DMA layout and chosen IOVA/page-size constraints to device drivers.

Risks:
- Memlock accounting is critical: pinned pages are charged before pinning completes and must be unwound exactly on every failure path.
- Long-term GUP (`FOLL_LONGTERM`) and DMA mapping semantics are sensitive for filesystem/COW/hugepage interactions.
- `ib_umem_find_best_pgsz()` affects HW page table format; subtle alignment mistakes can create invalid MR mappings.

Study notes:
- Read `ib_umem_get()` with `__ib_umem_release()` to understand the unwind model.
- `ib_umem_find_best_pgsz()` is one of the more algorithmic routines in this set; its mask accumulation explains how mixed SG contiguity constrains page size.

## `sources/bpf-next/drivers/infiniband/core/umem_dmabuf.c`
Purpose: `ib_umem` implementation backed by `dma-buf`, including attachment, pinning, SG trimming to requested offset/length, revocation, and reservation-lock coordination.

Important symbols/configuration:
- `ib_umem_dmabuf_map_pages()` / `ib_umem_dmabuf_unmap_pages()`: map an attachment, trim first/last SG entries in place to the requested range, wait on exporter fences, then restore on unmap.
- `ib_umem_dmabuf_get_with_dma_device()`: common attach/setup path.
- `ib_umem_dmabuf_get_pinned_*()` variants: pin exporter pages and optionally return with `dma_resv_lock` held.
- `ib_umem_dmabuf_attach_pinned_ops` and `_revocable_ops`: attach policy, including `invalidate_mappings` callback for revocable mappings.
- `ib_umem_dmabuf_revoke_locked()` / `ib_umem_dmabuf_revoke()` / `ib_umem_dmabuf_release()`: tear down mapping, unpin, mark revoked, and invoke driver callback once.

Dependencies:
- DMA-BUF core: `dma_buf_get/put`, `dma_buf_dynamic_attach`, `dma_buf_map_attachment`, `dma_buf_pin`, `dma_resv_*`.
- `uverbs.h` for `struct ib_umem_dmabuf` definition and generic release dispatch via `ib_umem_release()`.

Integration role:
- Allows RDMA registrations to target externally owned shared DMA memory instead of pinned anonymous/file-backed user pages.
- Revocable path is specifically for devices/drivers that can react to exporter invalidation without use-after-free.

Risks:
- SG trimming mutates exporter-provided SG entries in place; restore logic must always run or later users observe corrupted lengths/addresses.
- Callers must obey the reservation-lock protocol exactly, especially for revocable mappings where the callback can race with driver use.
- `revoked` state converts future map/access to failure; upper layers must propagate that into MR fault/error behavior.

Study notes:
- The locking contract is part of the API, not an implementation detail. The comments around `ib_umem_dmabuf_get_pinned_revocable_and_lock()` are the key behavioral spec.
- `nmap`, `first_sg_offset`, and `last_sg_trim` are the fields to track when debugging partial-range mappings.

## `sources/bpf-next/drivers/infiniband/core/umem_odp.c`
Purpose: on-demand-paging `ib_umem` support. It records an MM range plus notifier state instead of pinning upfront, then faults/maps pages lazily and tears them down on invalidation.

Important symbols/configuration:
- `ib_init_umem_implicit_odp()` and `ib_umem_odp_alloc_implicit()`: parent ODP object with no VA range, used to anchor children to an MM/TGID.
- `ib_init_umem_odp()`: computes aligned VA range, allocates PFN/DMA map storage, and inserts an `mmu_interval_notifier`.
- `ib_umem_odp_alloc_child()` and `ib_umem_odp_get()`: child or standalone ODP umem constructors.
- `ib_umem_odp_map_dma_and_lock()`: faults HMM PFNs, retries against interval invalidations, then returns with `umem_mutex` held so the caller can safely update device page tables.
- `ib_umem_odp_unmap_dma_pages()`: unmaps and clears mapped PFNs, dirtying writable pages when needed.
- `ib_umem_odp_release()`: frees notifier/map state and the PID reference.

Dependencies:
- HMM/MMU interval notifier APIs: `hmm_range_fault`, `mmu_interval_read_begin/retry`, `hmm_dma_map_alloc/free`.
- RDMA ODP helpers/macros from `rdma/ib_umem_odp.h`.

Integration role:
- Supplies lazy page fault plumbing for ODP-capable devices and transports.
- Couples userspace VA lifetime to driver-managed device page tables through notifier invalidations and explicit map/unmap calls.

Risks:
- The visible `ib_umem_odp_map_dma_and_lock()` stops after validating HMM PFN state; device-specific DMA mapping/page-table population clearly continues elsewhere, so lock handoff semantics are easy to misuse.
- MM lifetime is delicate: implicit parent uses `mmgrab`, child/normal ODP constructors temporarily require `mmget_not_zero()` for notifier insertion.
- Hugepage/page-shift mismatches are rejected late during fault processing.

Study notes:
- Track three layers separately: object lifetime (`tgid`, `owning_mm`), notifier coverage (`start/end`), and current mapped PFNs (`map.pfn_list`, `npages`).
- Retry logic around `mmu_interval_read_retry()` is central to correctness under concurrent invalidation.

## `sources/bpf-next/drivers/infiniband/core/user_mad.c`
Purpose: userspace MAD/SMI/GSI character-device interface. It registers per-port `umad`/`issm` devices, manages MAD agents per open file, and moves MAD send/receive traffic between userspace and kernel MAD core.

Important symbols/configuration:
- Device model: `ib_umad_device`, `ib_umad_port`, `ib_umad_file`, `ib_umad_packet`.
- Limits/minors: `IB_UMAD_MAX_AGENTS`, `MAX_UMAD_RECV_LIST_SIZE`, fixed/dynamic major/minor layout.
- Core handlers: `send_handler()` and `recv_handler()` convert MAD completions/receives into queued `ib_umad_packet`s.
- I/O paths: `ib_umad_read()`, `ib_umad_write()`, `copy_recv_mad()`, `copy_send_mad()`, `copy_rmpp_mad()`.
- Agent control/ioctl: `ib_umad_reg_agent`, `ib_umad_reg_agent2`, `ib_umad_unreg_agent`, `ib_umad_enable_pkey`.
- SM device path: `ib_umad_sm_open()` / `ib_umad_sm_close()` toggle `IB_PORT_SM`.

Dependencies:
- RDMA MAD core: `ib_register_mad_agent`, `ib_post_send_mad`, `ib_free_recv_mad`, `ib_create_send_mad`, RMPP helpers, AH creation.
- Device/client plumbing via `ib_client`, cdev/class sysfs APIs, network namespace access checks.

Integration role:
- Exposes low-level management datagram access to userspace tools/daemons.
- Provides both generic MAD traffic (`umad`) and exclusive subnet-manager capability toggling (`issm`) per port.
- Publishes ABI/device info through class attributes and `ib_client.get_nl_info`.

Risks:
- Send-list duplicate filtering is protocol-sensitive; the code intentionally rejects some same-TID cases more aggressively than the spec minimally requires.
- Receive queue growth is bounded, but still large; dropped packets occur once `recv_list_size` exceeds `MAX_UMAD_RECV_LIST_SIZE`.
- File/port teardown is heavily concurrent with agent callbacks and device removal; `agents_dead` plus `file_mutex`/`mutex` ordering is critical.
- Legacy ABI handling (`use_pkey_index`, old/new headers, compat method mask packing) is easy to break.

Study notes:
- The open file is the unit of agent namespace: agent IDs are per-file, not global.
- `ib_umad_write()` is the best place to understand outbound MAD assembly, AH derivation, TID rewriting, and RMPP handling.

## `sources/bpf-next/drivers/infiniband/core/uverbs.h`
Purpose: internal header for the `ib_uverbs` subsystem, defining core device/file/event object types and shared helpers used by userspace verbs command handlers.

Important symbols/configuration:
- Inline helpers: `ib_uverbs_init_udata()`, `ib_uverbs_init_udata_buf_or_null()`, `make_port_cap_flags()`, `ib_uverbs_get_async_event()`, `ib_uverbs_dmabuf_done()`.
- Core object types: `ib_uverbs_device`, `ib_uverbs_event_queue`, `ib_uverbs_async_event_file`, `ib_uverbs_completion_event_file`, `ib_uverbs_dmabuf_file`.
- Event-bearing wrappers: `ib_uevent_object`, `ib_usrq_object`, `ib_uqp_object`, `ib_uwq_object`, `ib_ucq_object`, `ib_uxrcd_object`.
- Flow-spec overlay union `ib_uverbs_flow_spec` bridges UAPI spec variants to kernel parsing.
- Declares many cross-file entry points used by command code and event code.

Dependencies:
- RDMA core headers for verbs, umem, UAPI structs, standard object IDs, and named ioctl infrastructure.
- Linux object/lifetime primitives: `kref`, `completion`, `srcu`, `rb_root`, `cdev`.

Integration role:
- Central type contract between command parsing (`uverbs_cmd.c`), event machinery, mmap/dmabuf support, and the rest of `ib_uverbs`.
- Encodes lifetime rules directly in comments; those rules are as important as the struct layouts.

Risks:
- Many structs embed `ib_uobject`; reference ownership between VFS, main uverbs file, async/completion event files, and destroy paths is subtle.
- `make_port_cap_flags()` intentionally preserves a historical ABI quirk around `IB_UVERBS_PCF_IP_BASED_GIDS`; changes must remain ABI-compatible.

Study notes:
- The lifetime comment block at the top is worth treating as design documentation.
- `ib_uverbs_get_async_event()` shows the default-vs-explicit async-event-file pattern used by object creation code.

## `sources/bpf-next/drivers/infiniband/core/uverbs_cmd.c`
Purpose: large legacy/write-path implementation for userspace verbs commands. It parses UAPI requests, resolves uobjects, invokes driver ops, manages responses/compat sizing, and defines the write-command ABI table.

Important symbols/configuration:
- Request/response plumbing: `uverbs_request()`, `uverbs_response()`, `uverbs_response_length()`, and `uverbs_req_iter` for flex-array parsing.
- Context setup: `ib_alloc_ucontext()`, `ib_init_ucontext()`, `ib_uverbs_get_context()`.
- Major command handlers visible here: PD/MR/MW/CQ/QP/AH/SRQ/XRCD/WQ/RWQ indirection table/flow creation, query, modify, destroy, post send/recv, multicast attach/detach.
- Flow parsing: `kern_spec_to_ib_spec_*`, `ib_uverbs_kern_spec_to_ib_spec_filter()`, `flow_resources_alloc()`.
- ABI declaration layer: `UAPI_DEF_*` macros and `uverbs_def_write_intf[]`, which binds command numbers to handler functions, struct sizes, response presence, udata presence, and required device ops.

Dependencies:
- Heavy use of uobject helpers (`uobj_alloc`, `uobj_get_*`, `uobj_perform_destroy`, `rdma_lookup_put_uobject`, `rdma_alloc_commit_uobject`) and device ops tables.
- RDMA core object creators/query/modify APIs and capability checks (`rdma_uattrs_has_raw_cap`, `ib_check_mr_access`, `ib_query_port`, etc.).
- `uverbs.h` types and event wrappers.

Integration role:
- This is the concrete ABI executor for classic `write()`/`write_ex()` verbs commands.
- It mediates between user buffers and per-device driver ops while preserving stable struct-extension semantics through truncation/zero-fill and `response_length`.
- `uverbs_def_write_intf[]` is effectively the command manifest for the legacy interface.

Risks:
- This file mixes ABI parsing, lifetime management, and hardware object creation; error unwinds are dense and easy to destabilize.
- Many handlers depend on reserved/comp_mask validation for forward compatibility; accepting garbage here can freeze bad ABI.
- Posting WQEs (`ib_uverbs_post_send`, `ib_uverbs_unmarshall_recv`) is especially sensitive to bounds, overflow, and object-reference leaks.
- XRCD sharing via inode-keyed RB tree is subtle and must stay synchronized with destroy semantics.
- Flow-spec parsing has strict size/alignment rules and protocol-specific field limits (IPv6 flow label, VXLAN tunnel ID).

Study notes:
- For ABI research, start with `uverbs_def_write_intf[]`; it tells you which commands exist, their struct contracts, and required driver hooks.
- For object lifetime patterns, compare `alloc/create` handlers with corresponding `destroy` handlers; most follow the same `uobj_alloc -> driver op -> finalize` model.
- `uverbs_req_iter` is the pattern to watch for commands carrying arrays or variable-sized trailing data.
