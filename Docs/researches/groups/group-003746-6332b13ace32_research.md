## `sources/bpf-next/include/linux/bnxt/ulp.h`
- Purpose: public kernel header for the Broadcom `bnxt` Ethernet driver’s ULP interface, mainly for RDMA/FW control auxiliary devices and shared interrupt/resource management.
- Important symbols:
  - `enum bnxt_auxdev_type` identifies auxiliary child devices (`RDMA`, `FWCTL`).
  - `struct bnxt_aux_priv` wraps `auxiliary_device` plus backpointer to `bnxt_en_dev`.
  - `struct bnxt_msix_entry` describes MSI-X vector/ring/db mapping shared with ULPs.
  - `struct bnxt_ulp_ops` is the callback vtable; `ulp_async_notifier()` is explicitly BH-context and non-sleepable.
  - `struct bnxt_fw_msg` is a generic firmware request/response envelope.
  - `struct bnxt_ulp` stores ULP registration state, async-event bitmap, and MSI-X count.
  - `struct bnxt_en_dev` is the exported L2-facing device descriptor with flags, BAR/db geometry, MSI-X/context counts, and `en_dev_lock`.
- Configuration/state:
  - Capability/resource flags in `bnxt_en_dev->flags` encode RoCE version support, VF mode, resource-limiting, and ULP stopped state.
  - Constants bound RoCE MSI-X usage (`BNXT_MAX_ROCE_MSIX`, VF/PF-specific minima/maxima).
- Dependencies: `linux/auxiliary_bus.h`, RCU access (`__rcu`, `rcu_access_pointer`), PCI/netdevice types, mutexes, and forward-declared `bnxt`/firmware async completion structs.
- Integration role: acts as the contract between the core NIC driver and upper-layer consumers, including lifecycle (`bnxt_register_dev()`, `bnxt_unregister_dev()`), IRQ stop/restart, async event registration, firmware messaging, and auxiliary-device add/del/init flows.
- Risks:
  - `bnxt_ulp_registered()` dereferences `edev->ulp_tbl->ulp_ops` without checking `ulp_tbl`; callers must ensure `ulp_tbl` exists.
  - BH-context callback constraints are easy to violate.
  - Resource counts/flags are shared mutable state and rely on external locking/RCU discipline.
- Study notes: read this together with the `bnxt` implementation that populates `ulp_tbl`, handles SR-IOV (`bnxt_ulp_sriov_cfg()`), and allocates auxiliary IDs.

## `sources/bpf-next/include/linux/bootconfig.h`
- Purpose: defines the in-kernel XBC (extra boot config) tree format, parser entry points, and traversal helpers; also partially shared with `tools/bootconfig`.
- Important symbols:
  - Magic/alignment constants: `BOOTCONFIG_MAGIC`, `BOOTCONFIG_ALIGN`.
  - `xbc_calc_checksum()` is a simple byte-sum checksum for embedded bootconfig payloads.
  - `struct xbc_node` is a packed tree node with 16-bit indexes for sibling/child/parent/data.
  - Node classifiers: `xbc_node_is_value()`, `xbc_node_is_key()`, `xbc_node_is_array()`, `xbc_node_is_leaf()`.
  - Tree APIs: root/parent/child/next/data getters, search helpers, iteration macros, key composition, parser init/cleanup, and embedded config accessor.
- Configuration/state:
  - Hard limits are compile-time constants: `XBC_DATA_MAX`, `XBC_NODE_MAX`, `XBC_KEYLEN_MAX`, `XBC_DEPTH_MAX`.
  - `CONFIG_BOOT_CONFIG_EMBED` gates `xbc_get_embedded_bootconfig()`.
  - `__KERNEL__` changes included headers and intended consumers.
- Dependencies: kernel init section annotations, kernel types, and externally implemented parser/tree storage.
- Integration role: central ABI for early boot config parsing and later lookup/traversal by kernel subsystems; macros support structured iteration without exposing parser internals.
- Risks:
  - Packed `u16` indexing caps scale and makes corruption-sensitive parsing.
  - Many helpers assume a well-formed tree; iteration macros will misbehave if parent/child links are invalid.
  - `__init`-annotated functions/data imply boot-time lifetime assumptions.
- Study notes: the header is mostly interface and traversal semantics; actual parsing, storage backing, and error handling live elsewhere.

## `sources/bpf-next/include/linux/bootmem_info.h`
- Purpose: tracks bootmem-origin metadata encoded in `page->private`, mainly for memory hotplug and freeing boot-time allocations into the buddy allocator.
- Important symbols:
  - `enum bootmem_type` defines encoded low-bit tags such as `SECTION_INFO`, `MIX_SECTION_INFO`, `NODE_INFO`.
  - Under `CONFIG_HAVE_BOOTMEM_INFO_NODE`, exported helpers register node/memmap ownership and manipulate per-page bootmem refs.
  - `bootmem_type()` and `bootmem_info()` decode `page->private` into type and payload.
  - `free_bootmem_page()` has two implementations: metadata-aware under the config option, simple `free_reserved_page()` fallback otherwise.
- Configuration/state:
  - Feature-gated behavior changes substantially with `CONFIG_HAVE_BOOTMEM_INFO_NODE`.
  - Encoding convention: low 4 bits of `page->private` are type, high bits are info payload.
- Dependencies: `linux/mm.h`, `linux/kmemleak.h`, `struct page`, PFN helpers, page refcounting, and VM bug checks.
- Integration role: provides a narrow interface for code that needs to release memblock-allocated pages later while preserving hotplug-specific metadata.
- Risks:
  - Reuses `page->private`; any conflicting page-private consumer would be fatal.
  - `free_bootmem_page()` asserts `page_ref_count(page) == 2` and only accepts section-info types in the hotplug-aware path.
  - Fallback path silently treats everything as reserved-page freeing plus kmemleak notification.
- Study notes: this header is mostly about encoding and conditional semantics; the actual producers of `page->private` state are outside the prompt.

## `sources/bpf-next/include/linux/bottom_half.h`
- Purpose: minimal API for disabling/enabling bottom halves (softirq processing) with optional tracing/RT-specific implementations.
- Important symbols:
  - `__local_bh_disable_ip()` either calls an external implementation (`CONFIG_PREEMPT_RT` or `CONFIG_TRACE_IRQFLAGS`) or just bumps `preempt_count`.
  - `local_bh_disable()`, `local_bh_enable_ip()`, `local_bh_enable()` are the public inline wrappers.
  - `local_bh_blocked()` is only meaningful on `CONFIG_PREEMPT_RT`.
- Configuration/state:
  - Behavior changes materially under `CONFIG_PREEMPT_RT` and `CONFIG_TRACE_IRQFLAGS`.
  - Uses `SOFTIRQ_DISABLE_OFFSET` in preempt-count accounting.
- Dependencies: instruction-pointer capture (`_THIS_IP_`), preemption APIs, barriers, and out-of-line enable/disable implementations.
- Integration role: common low-level synchronization primitive used by networking and other softirq-adjacent code.
- Risks:
  - The non-RT fast path is intentionally minimal; correctness depends on callers matching disable/enable counts.
  - `local_bh_blocked()` is a stub on non-RT, so code must not rely on it generically.
- Study notes: this file is interface glue; real semantics live in preemption/softirq core code.

## `sources/bpf-next/include/linux/bpf-cgroup-defs.h`
- Purpose: shared type definitions for cgroup-BPF attachment state, kept separate from the heavier operational header.
- Important symbols:
  - `CGROUP_LSM_NUM` is `10` only when `CONFIG_BPF_LSM` is enabled.
  - `enum cgroup_bpf_attach_type` enumerates all cgroup attach hooks, including a reserved LSM range `[CGROUP_LSM_START, CGROUP_LSM_END]`.
  - `struct cgroup_bpf` stores effective program arrays, attached program lists/flags/revisions, storage list, inactive temp array, refcount, and deferred release work.
- Configuration/state:
  - Entire structure is replaced by empty `struct cgroup_bpf {}` when `CONFIG_CGROUP_BPF` is off.
  - `effective[]`, `progs[]`, `flags[]`, `revisions[]` are indexed by `MAX_CGROUP_BPF_ATTACH_TYPE`.
- Dependencies: RCU program arrays, hlist/list APIs, percpu refcounts, and workqueues.
- Integration role: embeds into cgroup state and backs attach/query/detach/update flows handled elsewhere.
- Risks:
  - Many arrays are indexed by attach type; enum ordering stability matters.
  - `inactive` is explicitly temporary state for attach/detach and needs careful lifetime handling.
- Study notes: pair this with `bpf-cgroup.h` for execution macros and attach APIs.

## `sources/bpf-next/include/linux/bpf-cgroup.h`
- Purpose: operational interface for cgroup-attached BPF programs, including attach-type mapping, storage objects, execution wrappers, and attach/query APIs.
- Important symbols:
  - `to_cgroup_bpf_attach_type()` maps UAPI `enum bpf_attach_type` to internal cgroup attach types.
  - `cgroup_bpf_enabled_key[]` and `cgroup_bpf_enabled()` use jump labels for fast-path bypass.
  - Storage structs: `bpf_storage_buffer`, `bpf_cgroup_storage`, `bpf_cgroup_link`, `bpf_prog_list`.
  - Core execution hooks: `__cgroup_bpf_run_filter_*()` family for skb, socket, sock_addr, sock_ops, sysctl, sockopt, device checks.
  - Numerous `BPF_CGROUP_RUN_*` macros provide guard logic, locking, and return-value/flag plumbing.
  - Attachment/query entry points: `cgroup_bpf_prog_attach/detach/query`, `cgroup_bpf_link_attach`, helper proto lookup.
- Configuration/state:
  - Entire active API is gated by `CONFIG_CGROUP_BPF`; disabled builds get inline stubs/macros returning `0`, `retval`, or `-EINVAL`.
  - `CONFIG_BPF_LSM` also affects available attach types.
- Dependencies: `linux/bpf.h`, static keys, socket/cgroup/net headers, RCU program arrays, and BPF local storage types.
- Integration role: this is the execution and control-plane boundary between networking/sysctl/device code paths and cgroup-scoped BPF policy.
- Risks:
  - Macro wrappers hide locking and socket shape assumptions (`sk_fullsock`, `sk_to_full_sk`, `lock_sock`); misuse can change context/locking semantics.
  - Some attach points can return side-band flags in upper bits (`BPF_RET_BIND_NO_CAP_NET_BIND_SERVICE`).
  - Stubs on disabled configs can mask missing feature support if callers do not check for `-EINVAL`.
- Study notes: focus on which wrappers do opportunistic checks (`cgroup_bpf_enabled`, `cgroup_bpf_sock_enabled`) before invoking slower paths.

## `sources/bpf-next/include/linux/bpf-netns.h`
- Purpose: net-namespace-scoped BPF attachment interface.
- Important symbols:
  - `to_netns_bpf_attach_type()` maps only `BPF_FLOW_DISSECTOR` and `BPF_SK_LOOKUP`; everything else becomes `NETNS_BPF_INVALID`.
  - `netns_bpf_mutex` serializes updates.
  - Attach/query/detach/link APIs are declared for `CONFIG_NET`; disabled builds return `-EOPNOTSUPP`.
- Configuration/state:
  - Only compiled featurefully with `CONFIG_NET`.
- Dependencies: mutexes, `net/netns/bpf.h`, UAPI attach types, BPF program types.
- Integration role: narrow control-plane API for namespace-local BPF hooks.
- Risks:
  - Attach-type mapping is intentionally sparse; unsupported types fail by conversion or `-EOPNOTSUPP`.
  - Global mutex implies update serialization but potential contention.
- Study notes: implementation details are elsewhere; this header is mostly attachment surface.

## `sources/bpf-next/include/linux/bpf.h`
- Purpose: the central internal BPF kernel header. It defines core BPF program/map/link/trampoline/storage/iterator/offload/memory abstractions plus a large amount of inline execution and capability logic.
- Important symbols/configuration:
  - Core object model: `struct bpf_map_ops`, `bpf_map`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_prog_array`, `bpf_trampoline`, `bpf_dispatcher`, `bpf_struct_ops`, `bpf_token`.
  - Type systems: `enum bpf_type_flag`, `bpf_arg_type`, `bpf_return_type`, `bpf_reg_type`, `bpf_cgroup_storage_type`, `bpf_dynptr_type`, `btf_field_type`.
  - BTF-backed map value handling: `btf_record`, `bpf_obj_init*`, `bpf_obj_memcpy`, `bpf_obj_memzero`, `copy_map_value*`, `zero_map_value`.
  - Program execution contexts: `bpf_run_ctx`, `bpf_trace_run_ctx`, `bpf_tramp_run_ctx`, plus `bpf_set_run_ctx()` / `bpf_reset_run_ctx()`.
  - Fast-path program-array runners: `bpf_prog_run_array()`, `_uprobe()`, `_sleepable()`.
  - JIT/trampoline/dispatcher APIs are heavily feature-gated by `CONFIG_BPF_JIT`, `CONFIG_HAVE_STATIC_CALL`, `CONFIG_DYNAMIC_FTRACE_WITH_JMP`.
  - Many syscall-facing helpers and stubs are gated by `CONFIG_BPF_SYSCALL`; networking/offload pieces are further gated by `CONFIG_NET`, `CONFIG_INET`, `CONFIG_KEYS`, etc.
- Dependencies: this header fans into much of the kernel: crypto, files, memory control, BTF, RCU, static calls, modules, networking, perf, tracing, ftrace, workqueues, capabilities, and arch-specific text-poking/JIT support.
- Integration role:
  - Defines the stable internal contracts every BPF subsystem implementation uses: verifier hooks, map ops, program ops, helper prototypes, attach/link plumbing, storage/offload interfaces, and common execution helpers.
  - Acts as the hub joining BPF syscall, verifier, JIT, tracing, networking, local storage, cgroup, and struct_ops subsystems.
- Risks:
  - Heavy `#ifdef` branching means behavior and available APIs differ dramatically by build config.
  - Many inline helpers rely on strict lifetime/RCU/preemption rules (`migrate_disable`, `rcu_read_lock*`, recursion tracking, sleepable vs non-sleepable separation).
  - Structs like `bpf_map`, `bpf_prog_aux`, and `bpf_prog` are large, shared, and concurrency-sensitive; field semantics are easy to misuse.
  - Macro-generated declarations via `bpf_types.h` couple this header to enum ordering and config-dependent type registration.
- Study notes:
  - Start with `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_prog_array`, and `bpf_func_proto`.
  - Then trace the three main planes: verification (`bpf_verifier_ops`), execution (`bpf_prog_run_array*`/dispatchers/trampolines), and object lifecycle (`*_get/put/new_fd`, link/token helpers).
  - Treat most function declarations here as subsystem boundaries; implementation is intentionally elsewhere.

## `sources/bpf-next/include/linux/bpf_crypto.h`
- Purpose: registration interface for pluggable crypto backends usable by BPF-side facilities.
- Important symbols:
  - `struct bpf_crypto_type` is a backend vtable: transform allocation/free, algorithm lookup, key/authsize setup, encrypt/decrypt, IV/state sizing, flags, module owner, and a short backend name.
  - `bpf_crypto_register_type()` / `bpf_crypto_unregister_type()` manage backend lifecycle.
- Dependencies: crypto backends, module ownership, integer types.
- Integration role: provides an internal registry ABI rather than direct crypto operations.
- Risks:
  - The backend interface is raw-pointer based (`void *tfm`), so type safety is entirely by convention.
  - `name[14]` is small and fixed-size.
- Study notes: this is only the provider-facing contract; no consumer-side helper API is shown here.

## `sources/bpf-next/include/linux/bpf_lirc.h`
- Purpose: BPF attach/query/detach API surface for LIRC mode2 programs.
- Important symbols:
  - Under `CONFIG_BPF_LIRC_MODE2`: `lirc_prog_attach()`, `lirc_prog_detach()`, `lirc_prog_query()`.
  - Otherwise all return `-EINVAL`.
- Dependencies: UAPI BPF types and `struct bpf_prog`.
- Integration role: narrow subsystem-specific control-plane header.
- Risks:
  - Disabled-config stubs use `-EINVAL`, not `-EOPNOTSUPP`, so callers must interpret errors carefully.
- Study notes: nothing about runtime execution is visible here, only attachment plumbing.

## `sources/bpf-next/include/linux/bpf_local_storage.h`
- Purpose: internal framework for object-local BPF storage maps, with fast per-object lookup plus map-global tracking for cleanup.
- Important symbols:
  - `struct bpf_local_storage_map` extends `bpf_map` with hash buckets, bucket log, element size, and cache index.
  - `struct bpf_local_storage_data` holds backpointer to the storage map plus aligned user data.
  - `struct bpf_local_storage_elem` links one storage payload into both the owning object’s list and the map’s bucket list; state bits include `SELEM_*`.
  - `struct bpf_local_storage` is the owner-side container: small cache, hlist of elems, owner pointer, lock, mem charge, and refcount.
  - `bpf_local_storage_lookup()` provides cache-hit fast path plus RCU list fallback.
  - Allocation/linking/update/free APIs manage both owner-side and map-side membership.
- Configuration/state:
  - Cache size is fixed at `16`.
  - `BPF_LOCAL_STORAGE_MAX_VALUE_SIZE` is derived from kmalloc and stack/element overhead limits.
  - `DEFINE_BPF_STORAGE_CACHE()` builds a reusable cache-index allocator.
- Dependencies: `linux/bpf.h`, `filter.h`, RCU lists, hashing, BPF memory allocator, BTF, spinlocks.
- Integration role: shared substrate for task/socket/inode/etc. storage map types; the object itself owns element lifetime, while the map defines value layout and global cleanup visibility.
- Risks:
  - Commented ownership model is subtle: the map is not the primary owner.
  - Lockless lookup relies on RCU and cache coherency of `smap` pointers.
  - Dual-link/unlink state (`map` and `storage`) must be kept consistent; state flags suggest complex teardown sequencing.
- Study notes: understand the split between `bpf_local_storage` (per owner) and `bpf_local_storage_map` (global map definition) before reading implementations.

## `sources/bpf-next/include/linux/bpf_lsm.h`
- Purpose: BPF-LSM integration header exposing generated hook entry points, verifier hooks, trust/sleepability checks, inode storage access, and some dentry/xattr helpers.
- Important symbols:
  - `LSM_HOOK` macro expansion declares `bpf_lsm_<hook>()` for every hook in `lsm_hook_defs.h`.
  - `struct bpf_storage_blob` embeds per-object local storage.
  - `bpf_lsm_blob_sizes` provides offsets into security blobs.
  - `bpf_lsm_verify_prog()`, `bpf_lsm_is_sleepable_hook()`, `bpf_lsm_is_trusted()` gate verifier/runtime behavior.
  - `bpf_inode()` computes the BPF storage blob location inside `inode->i_security`.
  - Inode storage proto declarations and freeing helpers are exposed.
- Configuration/state:
  - Entire feature set is gated by `CONFIG_BPF_LSM`; otherwise inline stubs return `false`, `NULL`, or `-EOPNOTSUPP`.
- Dependencies: scheduler, core BPF/verifier types, LSM hook definitions, inode/dentry/xattr structures.
- Integration role: bridges BPF programs into the LSM hook framework and exposes storage/helpers specific to security-object attachment.
- Risks:
  - `bpf_inode()` does pointer arithmetic on `inode->i_security`; correct blob sizing and layout are critical.
  - Trust/sleepability properties affect verifier and runtime semantics, so mismatches would be serious.
- Study notes: the hook declaration macro shows breadth of integration, but not policy details; implementations are elsewhere.

## `sources/bpf-next/include/linux/bpf_mem_alloc.h`
- Purpose: internal BPF memory allocator API for fixed-size caches, variable-size allocations, and percpu variants, with optional destructor support.
- Important symbols:
  - `struct bpf_mem_alloc` tracks percpu caches, optional objcg, percpu mode, deferred work, and destructor context.
  - Init paths distinguish fixed-size (`bpf_mem_alloc_init(size != 0)`), variable-size (`size == 0`), generic percpu, and percpu-unit initialization.
  - Allocation/free APIs split into kmalloc-like (`bpf_mem_alloc`, `bpf_mem_free`, `_free_rcu`) and kmem_cache-like (`bpf_mem_cache_alloc/free`, raw free, flagful alloc).
  - `bpf_mem_alloc_set_dtor()` registers object and context destructors.
- Dependencies: compiler types, workqueues, memcg/object-cgroup support via forward declarations.
- Integration role: reusable allocator backing BPF subsystems that need controlled allocation behavior and deferred freeing.
- Risks:
  - API semantics change with `size == 0` vs nonzero.
  - Variable-size percpu allocation is explicitly restricted; callers must use the unit API.
  - Destructor/context lifetimes are asynchronous because freeing can be RCU/deferred.
- Study notes: the header documents intended usage patterns well; implementation details like cache refill and workqueue cleanup are not shown.

## `sources/bpf-next/include/linux/bpf_mprog.h`
- Purpose: generic in-kernel multi-program attachment framework for ordered sets of BPF programs/links, with double-buffered entry swapping and revision tracking.
- Important symbols:
  - Core structures: `bpf_mprog_fp` (program slot), `bpf_mprog_cp` (link slot), `bpf_mprog_entry` (active view), `bpf_mprog_bundle` (two entries + shared metadata), `bpf_tuple`.
  - Iteration macros: `bpf_mprog_foreach_tuple()` and `bpf_mprog_foreach_prog()`.
  - Lifecycle helpers: `bpf_mprog_bundle_init()`, `bpf_mprog_peer()`, count/revision helpers, entry copy/clear/grow/shrink/read/write, release tracking, and commit.
  - Control-plane APIs: `bpf_mprog_attach()`, `bpf_mprog_detach()`, `bpf_mprog_query()`.
  - Capability helpers: `bpf_mprog_supported()` and `bpf_mprog_detach_empty()` currently special-case `BPF_PROG_TYPE_SCHED_CLS`.
- Configuration/state:
  - Maximum slots: `BPF_MPROG_MAX = 64`, with one slot reserved for NULL termination in practice via `bpf_mprog_max()`.
  - Revision is an `atomic64_t` incremented on commit.
- Dependencies: core `linux/bpf.h`, RCU conventions, external locking by the embedding subsystem.
- Integration role: lets subsystems like TCX manage ordered program/link chains without reimplementing dependency-resolution and swap mechanics.
- Risks:
  - Correctness depends on the caller performing external locking and RCU grace periods around entry swaps.
  - `WRITE_ONCE`/`READ_ONCE` only protect individual slot visibility; broader structural consistency is caller-managed.
  - Non-link detach defers `bpf_prog_put()` until post-swap commit via `ref`.
- Study notes: the long header comment is the key design document; read it before the helpers.

## `sources/bpf-next/include/linux/bpf_trace.h`
- Purpose: very small wrapper header for BPF trace-related includes.
- Important symbols: only includes `trace/events/xdp.h`.
- Dependencies: trace event definitions for XDP.
- Integration role: convenience include point for code needing BPF trace/XDP event definitions.
- Risks: no local logic; only include dependency coupling.
- Study notes: this header is effectively a namespace shim.

## `sources/bpf-next/include/linux/bpf_types.h`
- Purpose: config-dependent registry list for BPF program types, map types, and link types, consumed through macro redefinition by other compilation units.
- Important symbols:
  - `BPF_PROG_TYPE(...)` entries map UAPI program types to internal operation family names and context types.
  - `BPF_MAP_TYPE(...)` entries map UAPI map types to internal `bpf_map_ops` symbols.
  - `BPF_LINK_TYPE(...)` enumerates supported link families.
- Configuration/state:
  - Availability depends heavily on `CONFIG_NET`, `CONFIG_BPF_EVENTS`, `CONFIG_CGROUP_BPF`, `CONFIG_INET`, `CONFIG_BPF_JIT`, `CONFIG_BPF_LSM`, `CONFIG_NETFILTER_BPF_LINK`, etc.
- Dependencies: macro consumers must define `BPF_PROG_TYPE`, `BPF_MAP_TYPE`, and/or `BPF_LINK_TYPE` before inclusion.
- Integration role: central declarative list used to generate extern declarations, tables, or switch-like registrations without duplication.
- Risks:
  - Order and macro expansion semantics matter.
  - Adding/removing entries changes generated declarations across the build.
- Study notes: read this together with macro redefinitions in `bpf.h` or table-building source files to see how it is consumed.

## `sources/bpf-next/include/linux/bpf_verifier.h`
- Purpose: internal verifier state/model header defining register, stack, CFG, SCC, logging, and auxiliary instruction metadata used by BPF verification and fixup passes.
- Important symbols/configuration:
  - Numeric limits: `BPF_MAX_VAR_OFF`, `BPF_MAX_VAR_SIZ`, `TMP_STR_BUF_LEN`, `INSN_BUF_SIZE`, `BPF_MAX_SUBPROGS`, `MAX_USED_MAPS`, `MAX_USED_BTFS`.
  - Core abstract-state structs: `bpf_reg_state`, `bpf_stack_state`, `bpf_reference_state`, `bpf_func_state`, `bpf_verifier_state`, `bpf_verifier_env`.
  - Register/stack typing: `enum bpf_stack_slot_type`, `enum bpf_iter_state`, ref-state types, spill helpers, range helpers.
  - Instruction metadata: `bpf_jmp_history_entry`, `bpf_insn_aux_data`, `bpf_iarray`.
  - Logging: `bpf_verifier_log`, `bpf_log_attr`, log levels and alignment helpers.
  - CFG/SCC/call-chain helpers: subprog info, SCC visit structures, successor queries, prune/jump/checkpoint marks.
  - Large exported verifier/fixup API surface for CFG analysis, kfunc handling, state copying/pruning, stack liveness, optimization passes, and BTF attach checking.
- Dependencies: core BPF header, BTF, filter stack constants, tnum/cnum arithmetic, plus many verifier/source-private types referenced by forward declaration.
- Integration role:
  - Encodes the verifier’s abstract machine: typed registers, stack slots, references, callback frames, and exploration state.
  - Serves as the contract between verifier core and auxiliary passes/fixups/JIT preparation code.
- Risks:
  - Many fields are ordering-sensitive; comments explicitly warn equality logic depends on layout.
  - State explosion and pruning correctness hinge on subtle metadata (`branches`, `equal_state`, `jmp_history`, SCC tracking).
  - Mixed bitfields/packed semantics in history and aux data make maintenance error-prone.
- Study notes:
  - Start with `bpf_reg_state`, `bpf_func_state`, `bpf_verifier_state`, `bpf_verifier_env`.
  - Then study helper macros for spilled regs/stack masks and the mark/query helpers for instruction aux data.
  - This header is interface plus data model; verification algorithms themselves are elsewhere.

## `sources/bpf-next/include/linux/bpfptr.h`
- Purpose: lightweight abstraction for pointers that may reference kernel or user memory, implemented as an alias of `sockptr_t`.
- Important symbols:
  - Constructors/checks: `bpfptr_is_kernel()`, `KERNEL_BPFPTR()`, `USER_BPFPTR()`, `make_bpfptr()`, `bpfptr_is_null()`.
  - Mutation/copy helpers: `bpfptr_add()`, `copy_from_bpfptr_offset()`, `copy_from_bpfptr()`, `copy_to_bpfptr_offset()`.
  - Allocation/string helpers: `kvmemdup_bpfptr_noprof()`/`kvmemdup_bpfptr()`, `strncpy_from_bpfptr()`.
- Dependencies: `linux/mm.h`, `linux/sockptr.h`, user-copy and kernel-nofault copy helpers, `kvmalloc`.
- Integration role: unifies syscall/kernel helper code that must accept either user or kernel pointers without duplicating branches.
- Risks:
  - Kernel-pointer reads use `copy_from_kernel_nofault`, so callers must still handle partial/failed copies.
  - Pointer arithmetic via `bpfptr_add()` assumes the wrapped pointer is valid and suitably typed.
- Study notes: this is a thin convenience layer; most semantics come directly from `sockptr_t` and copy helpers.
