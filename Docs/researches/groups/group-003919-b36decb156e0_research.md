## `sources/bpf-next/kernel/livepatch/core.c`
- Purpose/integration: main livepatch control plane. Owns global patch registry (`klp_patches`), `klp_mutex`, sysfs tree under `/sys/kernel/livepatch`, module load/unload hooks, relocation application, patch enable/disable lifecycle, and early/loaded object initialization.
- Key symbols/deps: symbol resolution via `kallsyms_*`/`module_kallsyms_on_each_symbol`; relocation flow `klp_resolve_symbols()` -> `klp_write_section_relocs()` -> `apply_relocate_add()`/`clear_relocate_add()`; object/func graph setup in `klp_init_patch_*`, `klp_init_object_loaded`; transition entrypoints `__klp_enable_patch()`, `__klp_disable_patch()` call into `transition.c` and `patch.c`.
- Risks/study notes: heavy correctness reliance on lock ordering and memory barriers around transition state; dynamic NOP insertion for replace-patches is subtle and easy to leak or misorder; module patching intentionally avoids taking module refs, so cleanup through `klp_module_going()` is critical; sysfs `enabled` only disables or reverses current transition, never re-enables a disabled patch.

## `sources/bpf-next/kernel/livepatch/core.h`
- Purpose/integration: small shared header exposing global patch list/mutex and callback helpers used across livepatch core, patching, and transition code.
- Key symbols/deps: `klp_for_each_patch*` iterators, `klp_is_object_loaded()`, and callback wrappers `klp_pre/post_patch_callback()` / `klp_pre/post_unpatch_callback()` which also manage `post_unpatch_enabled`.
- Risks/study notes: callback helpers encode lifecycle policy, especially “only run post-unpatch if pre-patch succeeded”; any caller bypassing these helpers could break callback symmetry.

## `sources/bpf-next/kernel/livepatch/patch.c`
- Purpose/integration: runtime function redirection engine. Manages `klp_ops` stacks per original function and installs/removes ftrace handlers that redirect execution to replacement functions.
- Key symbols/deps: `klp_ftrace_handler()` chooses active/new/previous/original implementation based on `func_stack`, `func->transition`, and `current->patch_state`; `klp_patch_func()` registers `ftrace_ops`; `klp_unpatch_func()` unregisters last handler or pops one stack entry. Depends on `transition.c` state model and `patch.h`/`core.h`.
- Risks/study notes: RCU/list semantics are central; handler assumes `func_stack` never becomes empty before `unregister_ftrace_function()` grace period; NOP entries intentionally suppress IP rewrite to restore original execution during replace transitions.

## `sources/bpf-next/kernel/livepatch/patch.h`
- Purpose/integration: declares `struct klp_ops` and patch/unpatch APIs used by core and transition code.
- Key symbols/deps: `struct klp_ops` holds global list node, per-original-function `func_stack`, and `ftrace_ops`; exported helpers are `klp_find_ops()`, `klp_patch_object()`, `klp_unpatch_object(s)`.
- Risks/study notes: header comments explain the stack-based instantaneous version switching model; understanding `func_stack` ordering is necessary before reading transition logic.

## `sources/bpf-next/kernel/livepatch/shadow.c`
- Purpose/integration: generic “shadow variable” facility for attaching livepatch-managed side data to arbitrary `<obj,id>` pairs.
- Key symbols/deps: global RCU hashtable `klp_shadow_hash`, spinlock `klp_shadow_lock`, allocator path `__klp_shadow_get_or_alloc()`, and cleanup APIs `klp_shadow_free()` / `klp_shadow_free_all()`. Constructor/destructor callbacks run under lock for uniqueness.
- Risks/study notes: API guarantees uniqueness but not data-level synchronization; callers must protect shadow payload semantics themselves. Constructors run in atomic context, so they cannot sleep. `free_all` deletes while iterating the hash, worth checking for macro safety in the current kernel hashtable implementation.

## `sources/bpf-next/kernel/livepatch/state.c`
- Purpose/integration: compatibility checker for livepatch-managed system state metadata (`struct klp_state`), especially for cumulative vs non-cumulative patches.
- Key symbols/deps: `klp_get_state()`, `klp_get_prev_state()`, internal `klp_is_state_compatible()`, exported `klp_is_patch_compatible()`. Depends on global patch ordering and `klp_transition_patch`.
- Risks/study notes: compatibility policy is simple but strict: replace patches must cover all prior modified states, and newer versions must be monotonic. `klp_get_prev_state()` is only valid during transition.

## `sources/bpf-next/kernel/livepatch/state.h`
- Purpose/integration: minimal declaration surface for state compatibility.
- Key symbols/deps: only exposes `klp_is_patch_compatible(struct klp_patch *patch)`.
- Risks/study notes: intentionally tiny; most semantics live in `state.c`.

## `sources/bpf-next/kernel/livepatch/transition.c`
- Purpose/integration: orchestrates safe per-task switching between old and new function sets during patch/unpatch transitions.
- Key symbols/deps: global `klp_transition_patch`, `klp_target_state`, delayed work `klp_transition_work`, scheduler hook gate `klp_sched_try_switch_key`, stack inspection path `klp_check_stack()`/`klp_try_switch_task()`, lifecycle functions `klp_init_transition()`, `klp_start_transition()`, `klp_try_complete_transition()`, `klp_reverse_transition()`, `klp_force_transition()`. Depends on `patch.c` func stacks and `core.c` patch state.
- Risks/study notes: correctness depends on task flags (`TIF_PATCH_PENDING`), explicit memory barriers, and reliable stack traces; force mode knowingly breaks consistency guarantees; replacement-patch cleanup is deferred until all tasks switch, then old patches/NOPs are removed asynchronously.

## `sources/bpf-next/kernel/livepatch/transition.h`
- Purpose/integration: exported transition control declarations for the livepatch subsystem.
- Key symbols/deps: extern `klp_transition_patch` plus init/start/complete/reverse/force APIs.
- Risks/study notes: no policy here, but this header marks the narrow interface between core enable/disable logic and transition engine.

## `sources/bpf-next/kernel/liveupdate/Kconfig`
- Purpose/integration: config surface for new Kexec Handover (`KEXEC_HANDOVER*`) and Live Update Orchestrator (`LIVEUPDATE*`) subsystems.
- Key symbols/deps: `KEXEC_HANDOVER` selects `MEMBLOCK_KHO_SCRATCH`, `KEXEC_FILE`, `LIBFDT`, `CMA`; `LIVEUPDATE` depends on `KEXEC_HANDOVER`; `LIVEUPDATE_MEMFD` layers memfd preservation support; debug/debugfs toggles gate observability and overlap checks.
- Risks/study notes: feature tree is explicitly kexec-based, not classic livepatch. `KEXEC_HANDOVER_ENABLE_DEFAULT` changes boot-time default via `kho=on/off`, which matters for behavior before userspace.

## `sources/bpf-next/kernel/liveupdate/Makefile`
- Purpose/integration: build wiring for KHO and LUO objects.
- Key symbols/deps: `luo-y` aggregates `luo_core.o`, `luo_file.o`, `luo_flb.o`, `luo_session.o`; feature objects are tied to config symbols `CONFIG_KEXEC_HANDOVER*` and `CONFIG_LIVEUPDATE`.
- Risks/study notes: `luo.o` is a multi-object composite; tracing runtime behavior requires following all four LUO source files together.

## `sources/bpf-next/kernel/liveupdate/kexec_handover.c`
- Purpose/integration: core Kexec Handover implementation. Tracks preserved memory in a custom radix tree, reserves scratch regions, builds/parses KHO FDT metadata, exposes preservation APIs for folios/pages/vmalloc/subtrees, and integrates with `kexec_file_load`.
- Key symbols/deps: enable path via `kho_enable`, `early_param("kho")`, `kho_reserve_scratch()`, `kho_populate()`, `kho_memory_init()`, `kho_fill_kimage()`, `kho_locate_mem_hole()`; preservation APIs `kho_preserve_*`, `kho_restore_*`, `kho_add/remove_subtree()`, `kho_alloc_preserve()`; metadata flow uses libfdt and ABI headers under `linux/kho/abi/*`; debugfs hooks and scratch overlap helpers come from `kexec_handover_internal.h`.
- Risks/study notes: this file mixes early boot, memblock, page allocator, CMA, vmalloc, and ABI serialization, so ordering is the dominant risk. The radix encoding/decoding and preserved-page `page->private` tagging are ABI-critical. Vmalloc preservation has nuanced assumptions: same ordering, supported vmalloc flags only, and chunk metadata itself is preserved through KHO.

## `sources/bpf-next/kernel/liveupdate/kexec_handover_debug.c`
- Purpose/integration: optional debug-only physical overlap check between candidate preserved regions and reserved scratch areas.
- Key symbols/deps: `kho_scratch_overlap()` scans `kho_scratch[]`; enabled only with `CONFIG_KEXEC_HANDOVER_DEBUG`.
- Risks/study notes: simple helper, but preservation APIs in `kexec_handover.c` use it as a guardrail against scribbling on scratch memory.

## `sources/bpf-next/kernel/liveupdate/kexec_handover_debugfs.c`
- Purpose/integration: debugfs observability for incoming/outgoing KHO FDT blobs and scratch region metadata.
- Key symbols/deps: per-blob tracking via `struct fdt_debugfs`, add/remove helpers `kho_debugfs_blob_add()` / `_remove()`, incoming/outgoing directory setup `kho_in_debugfs_init()` / `kho_out_debugfs_init()`, top-level `kho_debugfs_init()`.
- Risks/study notes: debugfs failures are intentionally non-fatal for KHO functionality. Blob exposure relies on preserved physical memory staying valid for debugfs readers.

## `sources/bpf-next/kernel/liveupdate/kexec_handover_internal.h`
- Purpose/integration: private cross-file declarations for KHO debugfs and debug helpers.
- Key symbols/deps: `struct kho_debugfs`, globals `kho_scratch`/`kho_scratch_cnt`, and config-gated inline stubs for debugfs and scratch-overlap support.
- Risks/study notes: important for understanding how non-debug builds collapse extra behavior to no-ops without ifdefs at call sites.

## `sources/bpf-next/kernel/liveupdate/luo_core.c`
- Purpose/integration: LUO top-level orchestration. Handles boot-time enablement, incoming/outgoing LUO FDT setup, `/dev/liveupdate` misc device, and top-level ioctls for session create/retrieve.
- Key symbols/deps: global state `luo_global`, early param `liveupdate`, startup paths `luo_early_startup()` / `luo_fdt_setup()`, reboot hook `liveupdate_reboot()`, open exclusivity via `luo_device_state.in_use`, ioctl dispatch table `luo_ioctl_ops`. Depends heavily on KHO APIs plus `luo_session_*` and `luo_flb_*`.
- Risks/study notes: open of `/dev/liveupdate` is singleton and also triggers session deserialization, so failure there blocks the whole userspace control plane. Incoming-tree parse errors can panic later via `luo_restore_fail()` policy.

## `sources/bpf-next/kernel/liveupdate/luo_file.c`
- Purpose/integration: file preservation engine for LUO sessions. Matches files to registered handlers, tracks preserved file instances, serializes/deserializes per-file metadata, and coordinates handler lifecycle callbacks across preserve/freeze/retrieve/finish phases.
- Key symbols/deps: global handler list `luo_file_handler_list`, xarray `luo_preserved_files`, per-file runtime struct `struct luo_file`; main APIs `luo_preserve_file()`, `luo_file_unpreserve_files()`, `luo_file_freeze()`, `luo_retrieve_file()`, `luo_file_finish()`, `luo_file_deserialize()`, plus handler registration functions. Integrates with FLBs through `luo_flb_file_*`.
- Risks/study notes: token uniqueness is session-local, while xarray uniqueness is handler-defined via `get_id()` or `struct file *`; that dual identity model matters. Deserialization/finish failure strategy is intentionally leak-on-failure instead of rollback. Freeze/unfreeze ordering is FIFO on freeze and reverse rollback on error.

## `sources/bpf-next/kernel/liveupdate/luo_flb.c`
- Purpose/integration: manages shared File-Lifecycle-Bound global state used by multiple preserved files/handlers, with reference-counted preserve/retrieve/finish semantics.
- Key symbols/deps: `struct luo_flb_private` access via `luo_flb_get_private()`, global registry `luo_flb_global`, per-handler dependency links `struct luo_flb_link`, outward APIs `liveupdate_register_flb()`, `liveupdate_unregister_flb()`, `liveupdate_flb_get_incoming()/get_outgoing()`, and lifecycle helpers `luo_flb_file_preserve/unpreserve/finish()`. FDT serialization setup comes from `luo_flb_setup_outgoing/incoming()` and `luo_flb_serialize()`.
- Risks/study notes: per-FLB lazy private init plus dual incoming/outgoing mutexes are central. Shared-state correctness depends on exact first-user/last-user transitions. Retrieval is demand-driven in the new kernel, so missing compatible strings or module availability can stall later finish paths.

## `sources/bpf-next/kernel/liveupdate/luo_internal.h`
- Purpose/integration: private LUO header defining shared utility types, panic-on-restore-failure policy, and cross-module function prototypes.
- Key symbols/deps: `struct luo_ucmd`, `luo_ucmd_respond()`, `luo_restore_fail`, `struct luo_file_set`, `struct luo_session`, plus declarations for session/file/FLB internals.
- Risks/study notes: `luo_restore_fail` hardwires deserialization failure policy to `panic()`, making LUO intentionally fail-stop rather than attempt partial recovery.

## `sources/bpf-next/kernel/liveupdate/luo_session.c`
- Purpose/integration: session container implementation for LUO. Owns incoming/outgoing session registries, session file descriptors, per-session ioctl handling, and serialization/deserialization of session metadata.
- Key symbols/deps: `struct luo_session_header` and `luo_session_global`; creation/retrieval paths `luo_session_create()` / `luo_session_retrieve()`; anon-inode based session file via `luo_session_getfile()`; reboot-path serializer `luo_session_serialize()` and boot-path `luo_session_deserialize()`. Delegates per-session file work to `luo_file_*`.
- Risks/study notes: session lookup is linear by name; fine for small counts but explicitly noted as O(n^2) risk during deserialization. Release path diverges sharply for outgoing vs incoming sessions: outgoing unpreserves, incoming finishes.

## `sources/bpf-next/kernel/locking/Makefile`
- Purpose/integration: build map for locking primitives and optional diagnostics under `kernel/locking/`.
- Key symbols/deps: base objects `mutex.o semaphore.o rwsem.o percpu-rwsem.o`; config-gated objects for lockdep, qspinlock, RT mutexes, torture tests, and `lock_events.o`; disables KCOV on directory and sanitizers/ftrace on selected files for correctness/perf.
- Risks/study notes: `lock_events.o` only exists with `CONFIG_LOCK_EVENT_COUNTS`; KASAN/KCSAN/ftrace exclusions around lockdep are deliberate to avoid recursive instrumentation.

## `sources/bpf-next/kernel/locking/irqflag-debug.c`
- Purpose/integration: tiny debug helper warning on invalid `raw_local_irq_restore()` usage.
- Key symbols/deps: `warn_bogus_irq_restore()` is `noinstr`, brackets `WARN_ONCE()` with `instrumentation_begin/end()`, and is exported.
- Risks/study notes: instrumentation suppression is the main point; this code must be callable from fragile IRQ/trace contexts.

## `sources/bpf-next/kernel/locking/lock_events.c`
- Purpose/integration: debugfs frontend for per-CPU lock event counters.
- Key symbols/deps: `lockevent_names[]` generated from `lock_events_list.h`; per-CPU storage `lockevents[lockevent_num]`; weak `lockevent_read()` for override; `.reset_counts` write handler; `init_lockevent_counts()` creates debugfs files under `lock_event_counts/`.
- Risks/study notes: reads sum counters lazily across CPUs, trading precision/perf for low hot-path overhead. Reset is intentionally slow. Paravirt-specific events are suppressed on bare metal by `skip_lockevent()`.

## `sources/bpf-next/kernel/locking/lock_events.h`
- Purpose/integration: enum and inline API for lock event accounting.
- Key symbols/deps: `enum lock_events` built from `lock_events_list.h`; config-gated per-CPU declaration and low-overhead `raw_cpu_*` increment/add helpers; no-op macros when `CONFIG_LOCK_EVENT_COUNTS=n`.
- Risks/study notes: counters are intentionally lossy under races; callers should treat them as statistics, not exact accounting.

## `sources/bpf-next/kernel/locking/lock_events_list.h`
- Purpose/integration: central event list used to generate both enum values and readable names for lock event counters.
- Key symbols/deps: `LOCK_EVENT(name)` macro expansion pattern; event groups for PV qspinlock, qspinlock, rqspinlock, rwsem, rtlock, rtmutex, and lockdep.
- Risks/study notes: this is effectively a shared schema file. Any reorder/addition changes both enum numbering and exported debugfs naming, so it is ABI-like for tooling that scrapes these counters.
