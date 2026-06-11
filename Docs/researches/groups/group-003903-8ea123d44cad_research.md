## `sources/bpf-next/kernel/bpf/helpers.c`

Purpose: central implementation of generic BPF helpers and kfuncs exposed across program types. This file is the kernel-side ABI layer between verifier-approved helper IDs / BTF kfunc registrations and concrete kernel behavior for maps, timers/workqueues, dynptrs, object lifetime, string ops, task/cgroup/key references, task_work, and iterator helpers.

Important symbols/configuration:
- `bpf_*_proto` tables define verifier-visible helper signatures: return kinds, arg kinds, sleepability, GPL gating, BTF IDs, and special memory qualifiers.
- `bpf_base_func_proto()` is the main dispatch gate from `enum bpf_func_id` to helper prototype, with capability filtering via `bpf_token_capable(..., CAP_BPF/CAP_PERFMON)` and lockdown checks for kernel reads.
- Async infra is built around `struct bpf_async_cb`, `struct bpf_hrtimer`, `struct bpf_work`, `struct bpf_async_kern`; operations are serialized with refcounts, `irq_work`, `call_rcu_tasks_trace()`, and per-cpu recursion guards.
- Dynptr support is implemented by `struct bpf_dynptr_kern` helpers such as `bpf_dynptr_from_mem`, `bpf_dynptr_read/write/data`, `bpf_dynptr_slice[_rdwr]`, `bpf_dynptr_adjust`, plus file-backed dynptr state in `struct bpf_dynptr_file_impl`.
- BTF kfunc registration happens through `BTF_KFUNCS_START/END(...)`, `generic_kfunc_set`, `common_kfunc_set`, and `kfunc_init()`.

Dependencies:
- Heavy coupling to verifier metadata and BTF: `linux/bpf_verifier.h`, `linux/btf.h`, `linux/btf_ids.h`, `struct btf_struct_meta`, `btf_record_has_field()`, verifier arg kinds like `ARG_PTR_TO_DYNPTR`.
- Relies on many kernel subsystems: cgroups, task/workqueues, hrtimers, RCU, slab allocators, keyrings, pid namespaces, perf/trace printing, file readers, and architecture-specific stack walking.
- Calls into other BPF subsystems for ringbuf helpers, skb/xdp dynptr IO, storage helpers, iteration, and tracing-only helpers declared `__weak`.

Integration role:
- Defines the shared helper/kfunc surface most BPF program types consume.
- Encodes verifier contracts directly in prototype metadata and in runtime invariants such as RCU-held checks for map access and zeroing on failed user-memory copies.
- Provides teardown hooks for map-embedded internal objects via `bpf_map_free_internal_structs()`.

Risks:
- Concurrency is subtle throughout async timer/work/task_work paths; many operations depend on exact refcount and grace-period ordering to avoid UAF or deadlock.
- Dynptr helpers vary by backing type; writable access is intentionally denied or indirect for readonly/file/nonlinear packet cases.
- String-format helper path (`bpf_bprintf_prepare`) is complex and security-sensitive because it sanitizes unsafe pointers and limits supported format specifiers.
- Capability gating in `bpf_base_func_proto()` is security critical; mistakes here widen helper exposure across program types.

Study notes:
- Read in slices: map helpers/protos, spinlocks, string conversion, bprintf path, async timer/workqueue, dynptrs, object/list/rbtree kfuncs, then task/cgroup/key/task_work helpers.
- Track the distinction between classic helper prototypes (`struct bpf_func_proto`) and BTF kfunc registrations; both are externally callable surfaces but governed differently.
- For async objects, follow reference ownership transitions in `__bpf_async_init()`, `bpf_async_schedule_op()`, `bpf_async_refcount_put()`, and `bpf_async_cancel_and_free()`.

## `sources/bpf-next/kernel/bpf/inode.c`

Purpose: implements bpffs, the minimal pseudo-filesystem used to pin BPF programs, maps, and links, expose some pinned objects for reading/iteration, and parse mount-time delegation options.

Important symbols/configuration:
- `enum bpf_type`, `bpf_any_get()`, `bpf_any_put()`, and `bpf_fd_probe_obj()` abstract over pinned object kinds.
- `bpf_get_inode()`, `bpf_mkdir()`, `bpf_mkprog()`, `bpf_mkmap()`, `bpf_mklink()`, `bpf_mkobj_ops()` create bpffs inodes and attach BPF object pointers via `i_private`.
- `bpffs_map_fops` plus seq helpers (`map_seq_*`) implement debug-only `cat` support for maps whose map ops provide `map_seq_show_elem`.
- `bpf_obj_pin_user()` / `bpf_obj_get_user()` are the user-facing pin/get paths used by `bpf(2)`.
- Mount options are parsed by `bpf_parse_param()` into `struct bpf_mount_opts`, including `delegate_cmds/maps/progs/attachs`; symbolic names are resolved via vmlinux BTF enums.

Dependencies:
- VFS core (`fs_context`, dentries, inode ops, seq_file, security hooks).
- BPF core object APIs for prog/map/link refcounting and fd creation.
- Optional preload integration via `preload/bpf_preload.h` and `bpf_preload_ops`.

Integration role:
- Serves as the persistence layer for BPF object pinning and iterator pinning.
- Exposes mount-policy knobs used for BPF token delegation without hardcoding enum names; BTF lookup lets `/proc/mounts` and mount parsing stay aligned with current enum definitions.
- Auto-populates special iterator links through `populate_bpffs()` if preload support is available.

Risks:
- `inode->i_private` carries live object pointers, so correct ref acquisition/release in creation, destruction, and lookup paths is essential.
- Delegation parsing mixes symbolic and numeric masks; incorrect privilege checks would broaden mount-based delegation.
- Map seq output is explicitly unstable/debug-only; consumers should not treat it as a stable ABI.
- `bpf_lookup()` reserves dotted names for future extensions, so filesystem semantics intentionally differ from a normal directory.

Study notes:
- Follow object lifetime across `bpf_obj_do_pin()`, inode destruction (`bpf_destroy_inode()`), and `bpf_obj_do_get()`.
- The mount-option/BTF-enum helpers are a distinct subsystem inside this file; they are about administration policy, not object pinning.
- `populate_bpffs()` is serialized by `bpf_preload_lock` because it crosses into a helper module and user-mode interaction.

## `sources/bpf-next/kernel/bpf/kmem_cache_iter.c`

Purpose: defines a BPF iterator target over global `kmem_cache` objects and exposes matching iterator kfuncs for programmatic traversal.

Important symbols/configuration:
- Open-coded iterator state is `struct bpf_iter_kmem_cache` / `struct bpf_iter_kmem_cache_kern`.
- Kfunc lifecycle: `bpf_iter_kmem_cache_new()`, `bpf_iter_kmem_cache_next()`, `bpf_iter_kmem_cache_destroy()`.
- Seq integration uses `kmem_cache_iter_seq_*` and `struct bpf_iter__kmem_cache` as the runtime context passed to iterator BPF programs.
- Registration is via `bpf_kmem_cache_reg_info` and `late_initcall(bpf_kmem_cache_iter_init)`; the context argument is typed with `bpf_kmem_cache_btf_id`.

Dependencies:
- Internal slab allocator structures from `../../mm/slab.h`, especially `slab_caches` and `slab_mutex`.
- Generic BPF iterator runtime: `bpf_iter_get_info()`, `bpf_iter_run_prog()`, target registration helpers.

Integration role:
- Bridges slab-cache enumeration into the generic BPF iterator framework and seq_file plumbing.
- Refcount manipulation keeps the current cache alive across unlock/relock boundaries, while boot caches with negative refcounts are explicitly excluded from refcount changes.

Risks:
- Iterator correctness depends on ad hoc slab refcount handling under `slab_mutex`; mistakes could leak or prematurely destroy caches.
- The seq path can miss entries if caches are deleted between rescans; the comment explicitly accepts this race as rare.
- This file depends on slab internals, so allocator refactoring could break assumptions.

Study notes:
- Compare the kfunc iterator API with the seq_file iterator path; both walk the same list but are used in different execution models.
- Pay attention to the destroy path: dropping the last ref may call `kmem_cache_destroy()` outside the mutex.

## `sources/bpf-next/kernel/bpf/link_iter.c`

Purpose: implements the `bpf_link` iterator target so BPF iterator programs can enumerate live BPF links.

Important symbols/configuration:
- `struct bpf_iter_seq_link_info` stores the current numeric link ID cursor.
- `bpf_link_seq_start()/next()/stop()/show()` drive enumeration using `bpf_link_get_curr_or_next()` and release each link with `bpf_link_put()`.
- `struct bpf_iter__bpf_link` is the BPF-visible iterator context.
- Registration is through `bpf_link_reg_info`, `DEFINE_BPF_ITER_FUNC(bpf_link, ...)`, and `late_initcall(bpf_link_iter_init)`.

Dependencies:
- BPF link core for ID-based lookup and refcounting.
- Generic BPF iterator runtime and seq_file support.
- BTF ID typing for `struct bpf_link`.

Integration role:
- Provides a standardized iterator target over link objects, parallel to other BPF iterators.
- Uses `__bpf_link_seq_show(..., in_stop)` so iterator programs can observe an end-of-stream callback when `stop()` sees `v == NULL`.

Risks:
- Refcount discipline is central: each returned link is acquired by lookup and must be dropped either in `next()` or `stop()`.
- Iteration order is ID-based, so it reflects current link ID allocation rather than filesystem or attachment topology.

Study notes:
- This is a compact example of the generic iterator pattern: seq cursor state, typed context struct, show callback, target registration.
- The stop-path callback behavior is worth noting because not every iterator target emits a final null-context run.

## `sources/bpf-next/kernel/bpf/liveness.c`

Purpose: implements verifier-side dataflow analyses for stack-slot liveness across subprograms/callbacks and register liveness across instructions. This is analysis code, not runtime BPF execution code.

Important symbols/configuration:
- Stack liveness state is rooted in `struct bpf_liveness`, `struct func_instance`, and per-instruction/per-frame masks in `struct per_frame_masks`.
- `bpf_stack_liveness_init()/free()`, `analyze_subprog()`, `compute_subprog_args()`, and `update_instance()` compute fixed-point stack-read / must-write / live-before sets.
- `struct arg_track` models FP-derived provenance through registers and spilled stack slots, including precise offsets, frame-known-but-offset-imprecise, and fully imprecise frame masks.
- `bpf_insn_successors()` and `bpf_jmp_offset()` define CFG successor logic used by both stack and register liveness passes.
- Register liveness uses `struct insn_live_regs` and `bpf_compute_live_registers()`.

Dependencies:
- Deeply coupled to verifier internals: `struct bpf_verifier_env`, `subprog_info`, `cfg.insn_postorder`, `insn_aux_data`, helper/kfunc summaries, callback detection, and verbose logging.
- Uses custom stack-bitset operations (`spis_*`) and callgraph metadata such as `subprog_topo_order`.

Integration role:
- Feeds verifier decisions about which stack slots/registers are live before an instruction.
- Handles subprog calls and callback-style helpers specially so ancestor-frame accesses are propagated correctly across call boundaries.
- Stores results in `env->insn_aux_data[i].live_regs_before` and query caches used by `bpf_stack_slot_alive()`.

Risks:
- This code is algorithmically dense and easy to break with subtle off-by-one or merge-lattice mistakes.
- Precision vs conservatism tradeoffs are explicit: imprecise FP-derived pointers often widen to “all slots in frame(s) may be read,” which can preserve safety but hurt precision/performance.
- Complexity guard `subprog_calls > 10000` prevents runaway recursive analysis; new callback patterns could pressure this limit.
- Successor computation and per-callsite instance reuse/merging must stay aligned with verifier CFG and call semantics.

Study notes:
- Read in phases: CFG successor logic, `arg_track` lattice, forward arg-provenance analysis, stack access recording, recursive subprog/callback analysis, then backward register liveness.
- The key idea is that stack liveness is inferred indirectly from FP-derived pointer provenance and helper/kfunc access summaries.
- `func_instance` is per `(depth, callsite)` rather than per subprog, because the same subprog can be called with different caller-frame relationships.

## `sources/bpf-next/kernel/bpf/local_storage.c`

Purpose: implements cgroup local storage maps, including shared and per-CPU variants, plus allocation/linking of storage objects to cgroups.

Important symbols/configuration:
- `struct bpf_cgroup_storage_map` wraps `struct bpf_map` with `spinlock_t lock`, an RB tree, and a linked list.
- Key shape depends on `attach_type_isolated()`: either full `struct bpf_cgroup_storage_key` or bare `u64 cgroup_inode_id`.
- Core map ops: `cgroup_storage_lookup_elem()`, `cgroup_storage_update_elem()`, `cgroup_storage_get_next_key()`, `cgroup_storage_seq_show_elem()`, and `cgroup_storage_map_ops`.
- Per-CPU helpers are split out as `bpf_percpu_cgroup_storage_copy()` and `bpf_percpu_cgroup_storage_update()`.
- Lifecycle helpers: `bpf_cgroup_storage_alloc()`, `bpf_cgroup_storage_link()`, `bpf_cgroup_storage_unlink()`, `bpf_cgroup_storage_free()`.

Dependencies:
- Compiled only under `CONFIG_CGROUP_BPF`.
- Depends on cgroup internals (`../cgroup/cgroup-internal.h`), BPF local storage abstractions, map value helpers (`copy_map_value`, `check_and_init_map_value`, spin-lock aware copying), RCU, RB trees, and per-CPU allocation.
- BTF validation via `cgroup_storage_check_btf()` ensures key types match the expected storage-key ABI.

Integration role:
- Acts as the backing map type for cgroup-attached BPF state.
- Associates a program’s auxiliary storage slots via `bpf_cgroup_storage_assign()`.
- Exposes storage contents to both BPF runtime lookups and bpffs seq dumping.

Risks:
- Storage objects are indexed in both RB tree and linked lists; link/unlink must update both structures under lock.
- Shared storage updates use buffer replacement plus RCU free; per-CPU updates rely on rounded allocation sizes and careful copy rules to avoid data leaks.
- `map_delete_elem` is intentionally unsupported; lifetime is governed by cgroup/program linkage, not arbitrary key deletion.
- Key comparison behavior changes with map key size, so callers must match the intended isolated/non-isolated mode exactly.

Study notes:
- Separate the map-object layer from per-cgroup storage-object lifecycle; they are related but distinct.
- Shared vs per-CPU paths diverge in allocation, copy/update semantics, and seq display, but share the same indexing/linkage machinery.
- `cgroup_storage_seq_show_elem()` is useful for understanding the externally visible layout differences between shared and per-CPU storage.
