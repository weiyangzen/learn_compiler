## `sources/bpf-next/kernel/auditsc.c`
- Purpose: core syscall/io_uring audit implementation for per-task `audit_context` lifecycle, rule matching, object collection, and record emission.
- Important symbols: `audit_filter_rules()` is the central rule evaluator across task creds, syscall metadata, inode/name objects, LSM props, argv, perms, and field comparisons; `__audit_syscall_entry()/__audit_syscall_exit()` and `__audit_uring_entry()/__audit_uring_exit()` bracket execution; `audit_log_exit()` assembles multi-record events; `audit_reset_context()` aggressively reinitializes reusable context state.
- Data structures: linked aux payloads (`audit_aux_data_*`), tree watch refs (`audit_tree_refs`), per-name objects in `ctx->names_list`, cached target pid/cred/LSM info, and special-case payload unions in `audit_context`.
- Dependencies: audit core helpers from `"audit.h"`, task credentials, RCU, fs/namei/path handling, LSM hooks (`security_*getlsmprop*`, `security_audit_rule_match()`), netfilter audit op enums, capability/filecap helpers, mq/ipc/socket/syscall helpers.
- Integration role: this file is the sink for many kernel hooks: process creation (`audit_alloc()`), syscall entry/exit, path lookup (`__audit_getname`, `__audit_inode`, `__audit_inode_child`), exec/capset/module/IPC/MQ/socket/fanotify/netfilter/time/seccomp/core-dump events, plus watch/tree matching for inode-based filters.
- Risks: lots of concurrency-sensitive code around RCU, rename seqlock walks, and deferred cleanup; logging paths depend on subtle `ctx->state/current_state/prio` transitions; OOM in tree tracking or aux allocation can intentionally promote events to auditable records; `audit_log_execve_info()` handles user memory carefully but can kill the task on `-EFAULT`.
- Study notes: track the state machine around `AUDIT_CTX_UNUSED/SYSCALL/URING`, `AUDIT_STATE_*`, and `AUDITSC_*`; compare filter-time data collection vs emit-time formatting; watch how inode/name collection and tree refs feed later exit-time filtering.

## `sources/bpf-next/kernel/backtracetest.c`
- Purpose: tiny regression-test module that emits known-good stack traces from multiple contexts when loaded.
- Important symbols: `backtrace_test_normal()`, `backtrace_test_bh()`, and `backtrace_test_saved()`; `module_init(backtrace_regression_test)`.
- Dependencies: `dump_stack()`, workqueues (`system_bh_wq`, `DECLARE_WORK`, `queue_work`, `flush_work`), optional `stack_trace_save()/stack_trace_print()` under `CONFIG_STACKTRACE`.
- Integration role: standalone self-test module, not production runtime logic.
- Risks: intentionally noisy kernel logs on module load; BH test depends on workqueue execution; saved-trace coverage disappears when `CONFIG_STACKTRACE` is off.
- Study notes: useful as a minimal example of process-context vs BH-context trace capture and config-gated test coverage.

## `sources/bpf-next/kernel/bounds.c`
- Purpose: build-time generator for numeric constants emitted into `include/generated/bounds.h`.
- Important symbols: `DEFINE(...)` calls for `NR_PAGEFLAGS`, `MAX_NR_ZONES`, `NR_CPUS_BITS`, `SPINLOCK_SIZE`, `LRU_GEN_WIDTH`, `__LRU_REFS_WIDTH`.
- Dependencies: Kbuild constant-generation macros plus config-dependent headers like `page-flags.h`, `mmzone.h`, `spinlock_types.h`.
- Integration role: compiled as a host/build helper; its raw asm output is post-processed by the build system rather than used at runtime.
- Risks: values depend on config (`CONFIG_SMP`, `CONFIG_LRU_GEN`) and structure/enum layout; changes here affect generated headers consumed elsewhere.
- Study notes: this is kernel build plumbing, not ordinary executable logic.

## `sources/bpf-next/kernel/bpf/Kconfig`
- Purpose: Kconfig surface for enabling the BPF subsystem, syscall API, JIT modes, preload config, and BPF LSM instrumentation.
- Important configuration: `BPF`, `BPF_SYSCALL`, `BPF_JIT`, `BPF_JIT_ALWAYS_ON`, `BPF_JIT_DEFAULT_ON`, `BPF_UNPRIV_DEFAULT_OFF`, `BPF_LSM`, plus arch capability toggles `HAVE_CBPF_JIT`, `HAVE_EBPF_JIT`, `ARCH_WANT_DEFAULT_BPF_JIT`.
- Dependencies: `BPF_SYSCALL` selects several kernel services (`IRQ_WORK`, RCU flavors, `BINARY_PRINTF`, net helpers); `BPF_LSM` depends on `BPF_EVENTS`, `SECURITY`, and `BPF_JIT`.
- Integration role: controls which BPF sources in `kernel/bpf/` are built and how runtime policy defaults are initialized.
- Risks: `BPF_JIT_ALWAYS_ON` removes interpreter fallback; unprivileged-BPF default-off changes security posture; config combinations directly gate map types, kfuncs, and LSM support.
- Study notes: read this alongside the Makefile to understand feature-to-object mapping.

## `sources/bpf-next/kernel/bpf/Makefile`
- Purpose: build manifest for `kernel/bpf/`, including config-dependent object selection and a few compilation workarounds.
- Important configuration: `obj-y := core.o`; major feature groups gated by `CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_NET`, `CONFIG_PERF_EVENTS`, `CONFIG_CGROUPS`, `CONFIG_INET`, `CONFIG_SYSFS`, `CONFIG_DMA_SHARED_BUFFER`, `CONFIG_BPF_LSM`.
- Special handling: `core.o` gets `-fno-gcse` on x86 GCC unless `CONFIG_BPF_JIT_ALWAYS_ON=y`; several hot-path files remove ftrace flags via `CFLAGS_REMOVE_*`.
- Integration role: ties Kconfig switches to concrete verifier/map/JIT/iterator/storage/object files.
- Risks: object order matters in at least one visible case: `bpf_lsm_proto.o` must precede `bpf_lsm.o` to influence BTF generation via `pahole` dedup behavior.
- Study notes: this file is the quickest inventory of subsystem slices: verifier (`verifier.o`, `backtrack.o`, `states.o`), maps (`arraymap.o`, `hashtab.o`, `arena.o`, etc.), iterators, BTF, JIT support.

## `sources/bpf-next/kernel/bpf/arena.c`
- Purpose: implements `BPF_MAP_TYPE_ARENA`, a sparse shared-memory arena bridging BPF programs and user mappings with kernel vmalloc backing.
- Important symbols: `struct bpf_arena`; `arena_map_ops`; VM hooks `arena_vm_fault()`, `arena_map_mmap()`, `arena_get_unmapped_area()`; allocation/free helpers `arena_alloc_pages()`, `arena_free_pages()`, `arena_reserve_pages()`; exported kfuncs `bpf_arena_alloc_pages`, `bpf_arena_free_pages`, `bpf_arena_reserve_pages`.
- Addressing model: kernel accesses use `kern_vm_start + low32(user_ptr)` with a 4 GiB window plus guard region (`KERN_VM_SZ`, `GUARD_SZ`), so user VMAs must stay within one 32-bit address band.
- Dependencies: BPF map core, vmalloc/page-table helpers, `range_tree` free-space tracking, memcg accounting, VM fault/mmap APIs, deferred free via `irq_work` and `work_struct`.
- Integration role: map type plus BTF kfunc provider; JITs can generate direct arena memory accesses, and user space mmaps the same logical region.
- Risks: locking is subtle (`rqspinlock_t` for range/PTE manipulation, `mutex` for VMA list); non-sleepable frees can intentionally defer or even leak inaccessible pages on allocation failure; correctness depends on synchronized PTE clearing, TLB flushes, and `zap_vma_range()` across all mapped VMAs.
- Study notes: focus on three planes separately: virtual-address translation, free-space tracking via `range_tree`, and dual-mapping lifecycle between kernel PTEs and user VMAs.

## `sources/bpf-next/kernel/bpf/arraymap.c`
- Purpose: implements classic array-family BPF maps plus several array-backed specializations: plain array, percpu array, prog array, perf-event array, cgroup array, and array-of-maps.
- Important symbols: `array_map_alloc_check()/array_map_alloc()`, `array_map_lookup_elem()`, `array_map_update_elem()`, JIT helpers `array_map_gen_lookup()` and `percpu_array_map_gen_lookup()`, iterator plumbing, and multiple `bpf_map_ops` tables.
- Key behaviors: index masking/speculation handling via `index_mask` and `bypass_spec_v1`; optional `BPF_F_MMAPABLE` vmalloc layout; percpu values stored as per-entry percpu pointers; prog arrays maintain poke-tracking for tail-call JIT patching.
- Dependencies: generic map helpers, BTF validation/printing, percpu allocators, perf-event and cgroup ref APIs, map-in-map metadata, SHA-256 hashing for `array_map_get_hash()`.
- Integration role: foundational map implementations used by syscall API, verifier-generated direct lookup code, iterators, tail calls, perf integration, and inner-map composition.
- Risks: special-map variants have distinct lifetime/refcount rules for stored pointers; `prog_array_map_poke_run()` must coordinate with JIT patch tables under mutex; mmapable arrays rely on page-aligned layout assumptions; percpu copy/update paths assume caller-provided buffer sizing conventions.
- Study notes: treat this as several related implementations sharing storage math and key handling, rather than one uniform map.

## `sources/bpf-next/kernel/bpf/backtrack.c`
- Purpose: verifier backtracking engine for scalar precision propagation across instruction history and parent verifier states.
- Important symbols: `bpf_push_jmp_history()`, `backtrack_insn()`, `bpf_mark_chain_precision()`, `bpf_mark_all_scalars_precise()`, plus `backtrack_state` bitmask helpers.
- Core idea: when a scalar must be exact, the verifier walks recorded jump/call/stack history backward to mark the contributing registers, spilled stack slots, and stack-arg slots as `precise` in checkpointed parent states.
- Dependencies: verifier environment/state structures, instruction decoding macros, jump history entries, subprog/callback metadata, bitmap helpers, verifier logging.
- Integration role: precision tracking supports safe pruning of verifier states without losing correctness around scalar ranges used in pointer arithmetic, comparisons, helper args, and subprog/callback transitions.
- Risks: many conservative fallbacks to “mark all scalars precise” on unsupported or inconsistent backtracking; correctness is sensitive to jump-history fidelity, frame transitions, and stack access annotations in `hist->flags`.
- Study notes: read the long comment above `bpf_mark_chain_precision()` carefully; it explains why current-state precise flags are intentionally skipped and why only checkpointed ancestors matter.

## `sources/bpf-next/kernel/bpf/bloom_filter.c`
- Purpose: implements keyless BPF bloom-filter map semantics using `map_push_elem` and `map_peek_elem`.
- Important symbols: `struct bpf_bloom_filter`, `hash()`, `bloom_map_push_elem()`, `bloom_map_peek_elem()`, `bloom_filter_map_ops`.
- Configuration: `map_extra` low 4 bits encode hash-function count; `BPF_F_ZERO_SEED` disables randomized seed; bitset size is derived from `max_entries * nr_hash_funcs * 7/5` and rounded to a power of two.
- Dependencies: Jenkins hash (`jhash/jhash2`), random seed generation, generic map allocator/BTF plumbing.
- Integration role: specialized probabilistic membership map with no delete/pop/iteration support.
- Risks: false positives are inherent; oversized `max_entries` can saturate to a 2^32-bit logical bitset mask; value size must remain userspace-accessible (`<= KMALLOC_MAX_SIZE`).
- Study notes: notable distinction is that lookup/update syscalls are intentionally not the main interface; BPF-side semantics are push/peek, not key/value retrieval.

## `sources/bpf-next/kernel/bpf/bpf_cgrp_storage.c`
- Purpose: cgroup-backed local storage map implementation plus helper prototypes for BPF programs.
- Important symbols: `DEFINE_BPF_STORAGE_CACHE(cgroup_cache)`, `cgroup_storage_ptr()`, `bpf_cgrp_storage_lookup_elem()/update_elem()/delete_elem()`, helpers `bpf_cgrp_storage_get` and `bpf_cgrp_storage_delete`.
- Dependencies: generic local-storage core in `bpf_local_storage.*`, cgroup fd lookup/ref management, RCU-safe access to `cgroup->bpf_cgrp_storage`, BTF ID for `struct cgroup`.
- Integration role: adapts generic owner-attached local storage to cgroup lifetime and fd-based syscall access; helper prototypes expose typed access to BPF programs.
- Risks: helper creation path refuses dying cgroups; lookup/update paths depend on correct RCU context and cache/locking flags; no key iteration support.
- Study notes: compare with inode storage to see the shared local-storage pattern and the owner-specific acquisition rules.

## `sources/bpf-next/kernel/bpf/bpf_inode_storage.c`
- Purpose: inode-backed local storage map implementation, mainly for BPF LSM / inode contexts.
- Important symbols: `DEFINE_BPF_STORAGE_CACHE(inode_cache)`, `inode_storage_ptr()`, fd-based syscall ops, helpers `bpf_inode_storage_get` and `bpf_inode_storage_delete`.
- Dependencies: generic local-storage core, inode storage blob lookup via `bpf_inode(inode)`, fd wrappers, RCU tracing locks, BTF ID for `struct inode`.
- Integration role: connects BPF local storage to inode owners, exposing both syscall CRUD via file descriptors and in-kernel helper access for typed inode pointers.
- Risks: storage only exists when `bpf_inode(inode)` returns a blob; helper comments assume callers hold a stable inode refcount; fd-based update/delete reject inodes without storage backing.
- Study notes: almost identical architecture to cgroup storage, but owner availability is conditional on inode blob support.

## `sources/bpf-next/kernel/bpf/bpf_insn_array.c`
- Purpose: implements `BPF_MAP_TYPE_INSN_ARRAY`, a read-only-from-BPF jump-table style map used to track instruction offsets and JITed instruction pointers.
- Important symbols: `struct bpf_insn_array`, `insn_array_map_ops`, lifecycle helpers `bpf_insn_array_init()`, `bpf_insn_array_ready()`, `bpf_insn_array_release()`, offset maintenance `bpf_insn_array_adjust*()`, and JIT hookup `bpf_prog_update_insn_ptrs()`.
- Layout: stores `values[]` plus a parallel `ips[]` array in one allocation; `map_direct_value_addr` exposes `ips` as the BPF-visible direct-value base.
- Dependencies: generic map allocation and BTF hooks; later integration with verifier/JIT code that mutates `xlated_off` and fills `jitted_off`/`ips`.
- Integration role: lets one frozen map describe selected program instruction sites and later resolve them to translated and JITed addresses.
- Risks: only one program may use a map at a time (`atomic_xchg(&used, 1)`); offsets must not point into the second half of `ldimm64`; initialization requires frozen map state.
- Study notes: distinguish `orig_off`, `xlated_off`, and `jitted_off`; this file mostly manages bookkeeping, while external verifier/JIT code supplies translations.

## `sources/bpf-next/kernel/bpf/bpf_iter.c`
- Purpose: core BPF iterator framework: target registration, link lifecycle, seq_file execution, and generic iterator helpers/kfuncs.
- Important symbols: target registry via `bpf_iter_reg_target()/bpf_iter_unreg_target()`, link attach path `bpf_iter_link_attach()`, seq setup `prepare_seq_file()`, custom reader `bpf_seq_read()`, runtime execution `bpf_iter_run_prog()`, helpers `bpf_for_each_map_elem`, `bpf_loop`, and numeric iterator kfuncs `bpf_iter_num_*`.
- Dependencies: seq_file, anon inodes, BPF link infrastructure, attach BTF IDs, target-provided `bpf_iter_reg` callbacks, RCU/migration handling for sleepable vs non-sleepable programs.
- Integration role: shared substrate for every concrete iterator target; map iterators can override `iter_seq_info`, other targets come from registered descriptors.
- Risks: seq semantics are specialized and capped (`MAX_ITER_OBJECTS`); `stop()` can run BPF and overflow handling is custom; link replacement validates type/attach identity but swaps programs under a global mutex.
- Study notes: split study into three layers: target registry, link/file plumbing, and per-object iteration semantics via `seq_ops` and `bpf_iter_meta`.

## `sources/bpf-next/kernel/bpf/bpf_local_storage.c`
- Purpose: generic owner-attached local-storage engine reused by cgroup/inode and other owner types.
- Important symbols: `struct bpf_local_storage_map`, `bpf_selem_alloc/free/link/unlink`, `bpf_local_storage_update()`, `bpf_local_storage_alloc()`, `bpf_local_storage_destroy()`, `bpf_local_storage_map_alloc/free()`, cache-index management.
- Core model: each owner has one `bpf_local_storage` containing a list of per-map elements; each map has hashed buckets of those same elements; updates must keep owner-list and map-bucket views consistent.
- Dependencies: map-specific callbacks for owner storage pointer and optional charging, RCU plus Tasks Trace grace periods, bucket spinlocks and per-owner locks, BTF record helpers for value copy/special-field cleanup.
- Integration role: shared implementation for all `bpf_local_storage_*` map types; owner-specific wrappers only provide pointer acquisition, free hooks, and helper prototypes.
- Risks: very concurrency-heavy; code has explicit lockless/race fallback paths (`bpf_selem_unlink_nofail`) and documents unlikely leak scenarios when lock acquisition fails; memory charging/un-charging must stay paired across owner/map unlink paths.
- Study notes: the important invariant is dual linking of each `selem` into both owner storage and map bucket, with RCU-delayed freeing only after both links are gone.
