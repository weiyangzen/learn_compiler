## `sources/lttng-modules/include/lttng/events.h`
Core public type/model header for LTTng kernel events, channels, sessions, and probe descriptors. It defines the metadata type system (`lttng_kernel_type_*`, `lttng_kernel_enum_desc`, `lttng_kernel_event_field`), event/channel polymorphic roots (`lttng_kernel_event_common`, `lttng_kernel_channel_common`), session trackers, and static-construction macros used by generated tracepoint code.
Important symbols are the compound-literal macros (`lttng_kernel_static_type_*`, `lttng_kernel_static_event_field`, enum entry helpers), per-CPU `lttng_dynamic_len_stack`, and `lttng_kernel_get_chan_common_from_event_common()` which dispatches event kinds to channel parents. Dependencies are broad: kernel list/kprobe/uprobe APIs plus LTTng ABI, tracer, endian, and version headers. Main risks are macro-heavy static initialization, subtle signedness/endian flags, and private-pointer based object layouts that must stay consistent with unseen implementations.

## `sources/lttng-modules/include/lttng/kernel-version.h`
Compatibility layer for kernel and distro version checks. It normalizes upstream and vendor kernel version codes and adds range predicates for Ubuntu, Debian, RHEL, SLE, Fedora, and RT kernels.
The key configuration surface is `LTTNG_LINUX_MAJOR/MINOR/PATCH`, with overflow handling for patchlevels `>= 256` to avoid `KERNEL_VERSION()` truncation. Integration role is central: many wrapper headers branch on these macros. Study note: SLE range logic is more complex than the others because it combines base kernel bounds with vendor sub-version bounds.

## `sources/lttng-modules/include/lttng/lttng-bytecode.h`
Public/internal header for LTTng filter/capture bytecode validation, specialization, and interpretation. It defines runtime bytecode storage, validation and execution stacks, object typing, and interpreter output formats.
Important symbols are `bytecode_runtime`, `vstack`/`estack`, `bytecode_get_index_data`, and the interpreter entrypoints (`lttng_bytecode_validate*`, `lttng_bytecode_specialize`, `lttng_bytecode_interpret`). It depends directly on event metadata (`events.h`, `events-internal.h`) and generic bytecode op definitions. Risks are fixed stack sizes (`INTERPRETER_STACK_LEN`), mixed kernel/user pointer handling, and type-specialization correctness across arrays, sequences, variants, and enum containers.

## `sources/lttng-modules/include/lttng/lttng-kernel-mj-gen-internal.h`
Internal API for metadata JSON generation. It exposes stateful emitters for JSON primitives, objects, arrays, and raw formatted values, backed by a small fixed-depth state stack in `lttng_kernel_mj_gen_private`.
Key symbols are `lttng_kernel_mj_gen_init`, primitive emitters, `*_open_*`/`*_close_*`, and `LTTNG_KERNEL_MJ_GEN_STACK_DEPTH`. It depends on `struct lttng_kernel_session` and `wrapper/stdarg.h`. Main risk is explicit in the API: `lttng_kernel_mj_gen_raw*` bypasses escaping/validation and can corrupt metadata JSON if callers misuse it.

## `sources/lttng-modules/include/lttng/msgpack.h`
Small serialization API for writing Msgpack into a caller-supplied buffer. The writer tracks bounds and nesting for arrays and maps.
Important symbols are `lttng_msgpack_writer`, the scalar/string/map/array emitters, and save/restore position helpers for backpatch-style workflows. It has minimal dependencies (`linux/types.h` or `stdint.h`). Study note: the ABI is intentionally low-level and buffer-oriented; correctness depends on callers respecting nesting and size limits, which are not enforced here beyond function return codes.

## `sources/lttng-modules/include/lttng/prio_heap.h`
Pointer-based max-heap API used by LTTng internals, notably read-side iterator scheduling. The heap stores opaque pointers and uses a caller-provided comparator `gt`.
Important symbols are `lttng_ptr_heap`, `lttng_heap_maximum`, and the external mutation APIs (`init`, `insert`, `remove`, `cherrypick`, `replace_max`). It depends only on kernel allocation flags. Risk areas are ownership/lifetime of pointed-to objects and the O(n) `cherrypick` path, which is explicitly slower than the standard heap operations.

## `sources/lttng-modules/include/lttng/probe-user.h`
Helpers for safe-ish user memory access from tracing paths. It exposes a fault-avoiding user string length routine and an inline checked copy helper.
Important symbols are `lttng_strlen_user_inatomic` and `lttng_copy_from_user_check_nofault()`, which wraps `access_ok`, disables page faults, and uses `__copy_from_user_inatomic`. Dependencies are on `wrapper/uaccess.h`. Integration role is to support trace fields sourced from user memory without sleeping; risk is that failures are collapsed to short/error paths, so callers must tolerate partial or zeroed data.

## `sources/lttng-modules/include/lttng/string-utils.h`
Declaration-only helper API for star-glob pattern detection and matching. It supports direct string matching and callback-based character access.
Important symbols are `strutils_is_star_glob_pattern`, `strutils_is_star_at_the_end_only_glob_pattern`, and the two `strutils_star_glob_match*` functions. There are no visible dependencies besides `size_t`/`bool` from ambient includes. Since implementations are absent, study should focus on where callback-based matching is needed to avoid materializing strings.

## `sources/lttng-modules/include/lttng/tp-mempool.h`
Per-CPU fixed-size buffer pool API intended for tracepoint fast paths. It provides init/destroy plus simple alloc/free over a bounded pool.
Configuration is fixed by `LTTNG_TP_MEMPOOL_NR_BUF_PER_CPU` and `LTTNG_TP_MEMPOOL_BUF_SIZE`. The contract explicitly requires callers to prevent preemption/interrupt races while manipulating the per-CPU freelist. Main risk is concurrency misuse: there is no exclusive-access enforcement in the API itself.

## `sources/lttng-modules/include/lttng/tracepoint-event-impl.h`
This is the main tracepoint code generator for LTTng kernel probes. It expands instrumentation macros through multiple stages to generate prototype checks, enum metadata, field metadata, size/alignment calculators, interpreter stack preparation, probe functions, event descriptors, provider tables, and module init/exit hooks.
Important integration symbols include the stage-specific `LTTNG_TRACEPOINT_EVENT_*` macro redefinitions, generated `__event_probe__*`, `__event_get_size__*`, `__event_prepare_interpreter_stack__*`, `__event_desc___*`, and `__probe_desc___*` objects. Dependencies span ring buffer APIs, user-copy helpers, tracer core, session ID trackers, and generated instrumentation headers via `TRACE_INCLUDE()`. Main risks are high macro complexity, cross-stage coupling, per-CPU dynamic-length stack correctness, filter/capture stack layout assumptions, and subtle behavior differences for user fields, big-endian bitfields, and event type dispatch.

## `sources/lttng-modules/include/lttng/tracepoint-event.h`
Lightweight front-end macro layer for declaring tracepoints from instrumentation headers. When `LTTNG_INSTRUMENTATION` is defined it emits `LTTNG_DECLARE_TRACE_EVENT`; otherwise most macros collapse away.
Important details are that zero-argument tracepoints are deliberately rejected with `static_assert`, and event classes/instances are mostly ignored at this layer. It depends on `wrapper/tracepoint.h`. Integration role is declaration-time compatibility, separate from the full code-generation done in `tracepoint-event-impl.h`.

## `sources/lttng-modules/include/lttng/tracepoint.h`
Small API for runtime tracepoint probe registration and global init/exit. It is the narrow abstraction between LTTng and kernel tracepoint plumbing.
Symbols are only `lttng_tracepoint_probe_register`, `lttng_tracepoint_probe_unregister`, `lttng_tracepoint_init`, and `lttng_tracepoint_exit`. Implementations are elsewhere, so this header mainly defines the external linkage surface.

## `sources/lttng-modules/include/lttng/tracer-core.h`
Minimal core tracer configuration header. Its main visible job is deciding whether ring-buffer payloads should preserve natural alignment (`RING_BUFFER_ALIGN`) based on kernel config.
Dependencies are `linux/list.h`, `linux/percpu.h`, and `ringbuffer/config.h`. Integration role is foundational: many later alignment decisions in ring-buffer and event code depend on whether `RING_BUFFER_ALIGN` is defined.

## `sources/lttng-modules/include/lttng/tracer.h`
Top-level tracer constants and cross-cutting definitions. It carries module version identifiers, CTF/TSDL metadata constants, alignment helper `lttng_alignof`, metadata timeout, and record flag space extension.
Dependencies include clock/compiler wrappers, vmalloc, tracer-core, and `events.h`, so it sits near the center of the include graph. Risks are mostly ABI/format related: constants like `CTF_SPEC_*`, `LTTNG_RFLAG_*`, and `LTTNG_MAX_SMALL_SIZE` shape interoperability with metadata and ring-buffer record handling.

## `sources/lttng-modules/include/lttng/types.h`
Staged type/export helper header reused during tracepoint metadata generation. It includes core event/tracer headers once, but intentionally leaves stage macros re-runnable on repeated inclusion.
Visible functionality is only under `STAGE_EXPORT_ENUMS` and `STAGE_EXPORT_TYPES`, where it emits enum entry arrays and named type descriptions. Integration role is code-generation support; risk is macro-stage misuse, since normal inclusion does almost nothing beyond the guarded base includes.

## `sources/lttng-modules/include/lttng/utils.h`
Tiny utility for hashing event names into a fixed-size hash table. `utils_borrow_hash_table_bucket()` computes `jhash(name, strlen(name), 0)` and masks with `hash_table_size - 1`.
Dependencies are `linux/jhash.h`, `linux/string.h`, and `linux/types.h`. The obvious risk is the power-of-two assumption on `hash_table_size`; the code uses bit-masking rather than modulo and does not validate the input.

## `sources/lttng-modules/include/ringbuffer/api.h`
Umbrella include for the ring-buffer public API. It combines backend, frontend, VFS, and the fast-path frontend API into one client-facing header.
Its main significance is build layering: comments note that `frontend_api.h` depends on client static inlines, so clients should include this composite header rather than piecing it together arbitrarily. No logic lives here.

## `sources/lttng-modules/include/ringbuffer/backend.h`
Backend read/write API plus numerous inline fast paths for copying raw bytes, kernel strings, Pascal strings, and user memory into ring-buffer pages. It also exposes record-reading helpers and the exported nofault copy wrapper.
Important symbols are `lib_ring_buffer_write`, `lib_ring_buffer_memset`, `lib_ring_buffer_strcpy`, `lib_ring_buffer_pstrcpy`, `lib_ring_buffer_copy_from_user_inatomic`, user-string variants, and `lib_ring_buffer_get_records_unread`. Dependencies include backend/frontend internals and `lttng/probe-user.h`. Risks center on page-boundary slow-path fallbacks, pagefault-disabled user access, and silent zero-fill on access failures.

## `sources/lttng-modules/include/ringbuffer/backend_internal.h`
Internal backend helpers and subbuffer-ID logic. It defines the overwrite-mode encoding for subbuffer identity (`offset`, `noref`, `index`), provides helpers to access backend pages, maintain record counters, and optimize copies/memsets.
Important symbols are `subbuffer_id*`, `lib_ring_buffer_clear_noref`, `lib_ring_buffer_set_noref_offset`, `update_read_sb_index`, `lib_ring_buffer_do_copy`, and `lib_ring_buffer_do_copy_from_user_inatomic`. Integration role is deep: frontend algorithms rely on these helpers for correctness. Risks are concurrency-sensitive atomic/CAS logic and architecture-dependent assumptions around word size and overwrite-mode packing.

## `sources/lttng-modules/include/ringbuffer/backend_types.h`
Backend storage layout for pages, subbuffers, counters, per-buffer backend state, and channel backend state. It is the structural counterpart to the backend algorithms.
Important symbols are `lttng_kernel_ring_buffer_backend_pages`, `lttng_kernel_ring_buffer_backend`, and `channel_backend`, including embedded CPU hotplug notifiers/nodes gated on kernel version. Dependencies include kernel-version/cpuhotplug wrappers and `ringbuffer/config`-visible types. Study note: `channel_backend` owns a copied `config` to survive client module unload, which is an important lifetime decision.

## `sources/lttng-modules/include/ringbuffer/config.h`
Defines the ring-buffer configuration model, client callback ABI, reservation context structures, alignment policy, and a few generic helpers. This is the contract between the tracing client and the reusable ring-buffer implementation.
Important symbols are `lttng_kernel_ring_buffer_client_cb`, `lttng_kernel_ring_buffer_config`, `lttng_kernel_ring_buffer_ctx`, reservation flags, `lib_ring_buffer_ctx_init`, `lib_ring_buffer_align`, and `lib_ring_buffer_check_config`. Dependencies are alignment helpers, tracer core, and `vatomic.h`. Risks are configuration-combination correctness and the need for client-provided fast-path equivalents of some callbacks.

## `sources/lttng-modules/include/ringbuffer/frontend.h`
Read-side/channel-management API for the ring buffer. It declares channel creation/destruction, read-open/release, snapshot/get-subbuf/put-subbuf workflows, resets, and many read-side counter accessors.
Important symbols are `channel_create`, `channel_destroy`, `for_each_channel_cpu`, `lib_ring_buffer_snapshot*`, `lib_ring_buffer_get_subbuf`, `lib_ring_buffer_put_subbuf`, `lib_ring_buffer_get_next_subbuf`, and finalized/disabled/status helpers. It depends on `frontend_internal.h`. Integration role is consumer-facing access to stream data and control.

## `sources/lttng-modules/include/ringbuffer/frontend_api.h`
Fast-path writer API. It handles CPU pinning/nesting control, reservation, commit, discard, subbuffer switching, and channel/buffer enable-disable helpers.
Important symbols are `lib_ring_buffer_get_cpu`, `lib_ring_buffer_put_cpu`, `lib_ring_buffer_try_reserve`, `lib_ring_buffer_reserve`, `lib_ring_buffer_commit`, and `lib_ring_buffer_try_discard_reserve`. Dependencies include `frontend.h`, percpu APIs, and `frontend_internal.h`. The main risks are recursion/nesting overflow, correctness of atomic reserve/commit paths, and the split between fast and slow paths on boundary cases.

## `sources/lttng-modules/include/ringbuffer/frontend_internal.h`
Internal synchronization and layout helpers for the ring buffer frontend. It provides offset/subbuffer math, timestamp compression overflow detection, declarations for slow paths, reader push/clear helpers, and delivery checks.
Important symbols are the offset helpers (`buf_offset`, `subbuf_offset`, `subbuf_align`, `subbuf_index`), `save_last_timestamp`, `last_timestamp_overflow`, `lib_ring_buffer_reserve_push_reader`, `lib_ring_buffer_check_deliver`, and `lib_ring_buffer_write_commit_counter`. Integration role is algorithmic glue for both write and read paths. Risk is high because these inline helpers encode the core wait-free invariants.

## `sources/lttng-modules/include/ringbuffer/frontend_types.h`
Frontend/channel/buffer state structures. It defines channel iterators, channel state, hot/cold commit counters, per-buffer iterators, and the main `lttng_kernel_ring_buffer` structure.
Important symbols are `lttng_kernel_ring_buffer_channel`, `lttng_kernel_ring_buffer`, `commit_counters_hot`, and `CHAN_WARN_ON`, which disables a channel on internal invariant failure. Dependencies include cpuhotplug, heap support, and config/backend types. Study note: many fields are explicitly split by hot/cold access patterns, showing careful cacheline-aware design.

## `sources/lttng-modules/include/ringbuffer/iterator.h`
Iterator API for record-by-record traversal of ring-buffer data. It exposes per-buffer and per-channel “next record” flows, current-record copying, iterator open/release, and payload file operations.
Important symbols are `lib_ring_buffer_get_next_record`, `channel_get_next_record`, `read_current_record`, and iterator lifecycle functions. It depends on backend/frontend/VFS headers. Integration role is sequential offline or live consumption above raw subbuffer access.

## `sources/lttng-modules/include/ringbuffer/nohz.h`
Small feature-gated API for NOHZ tick interactions. If `CONFIG_LIB_RING_BUFFER` is enabled it exposes real flush/stop/restart hooks; otherwise it compiles to no-ops.
This is a narrow integration seam for quiescent-state and timer behavior. Risk is low here; behavior depends entirely on unseen implementation and config.

## `sources/lttng-modules/include/ringbuffer/vatomic.h`
Abstraction over per-CPU/local vs shared/atomic-long counters. It provides uniform `v_read`, `v_set`, `v_add`, `v_inc`, `_v_dec`, and `v_cmpxchg` operations keyed off `config->sync`.
This header is critical to keeping fast paths generic across synchronization modes. Risks are semantic: callers must know when `_v_dec` is safe and must preserve the invariant that `config` is effectively constant along hot paths.

## `sources/lttng-modules/include/ringbuffer/vfs.h`
VFS-facing API and ioctl namespace for ring buffers. It declares file ops, open/release/poll/splice/mmap/ioctl helpers, and defines the kernel ABI command numbers used by userspace.
Important symbols are `lib_ring_buffer_file_operations` and the `LTTNG_KERNEL_ABI_RING_BUFFER_*` ioctl constants, including compat aliases and newer packet-population operations. Integration role is ABI-critical: these numbers and argument structures define the kernel/userspace stream interface. Risks are ioctl ABI stability and compat-mode correctness.

## `sources/lttng-modules/include/wrapper/bitops.h`
Compatibility wrapper for bitops details needed on older kernels. For kernels before 5.4 it adds `lttng_aligned_byte_mask(n)`, with endian-specific definitions.
This is a supporting header mainly consumed by user-access compatibility code. Risk is low but endian-sensitive.

## `sources/lttng-modules/include/wrapper/blkdev.h`
Block-layer compatibility wrapper. It selects the right include (`blkdev.h` vs `genhd.h`), normalizes `GENHD_FL_HIDDEN`, and optionally resolves non-exported `block_class`/`disk_type` via kallsyms when `CONFIG_KALLSYMS_ALL` is enabled.
Important symbols are `wrapper_get_block_class`, `wrapper_get_disk_type`, and `LTTNG_GENHD_FL_HIDDEN`. Main risks are runtime dependency on symbol lookup and graceful degradation to `NULL` when unavailable.

## `sources/lttng-modules/include/wrapper/compiler.h`
Compiler and kernel-API compatibility helpers. It rejects known bad GCC versions for ARM/AArch64, backfills `READ_ONCE`/`WRITE_ONCE`, defines `LTTNG_READ_ONCE` with pre-4.15 dependency ordering, provides `__LTTNG_COMPOUND_LITERAL`, and backfills `static_assert`.
This header is foundational for many other wrappers and macro-generated structures. Study note: the custom compound literal macro is heavily used by `events.h` static metadata builders.

## `sources/lttng-modules/include/wrapper/compiler_attributes.h`
Compatibility layer for compiler attribute macros, mainly `fallthrough`. It includes kernel `compiler_attributes.h` when available and otherwise defines `lttng_fallthrough` as a dummy statement/comment.
Purpose is to keep warning-clean switch fallthrough annotations across kernels. Risk is minimal.

## `sources/lttng-modules/include/wrapper/cpu.h`
CPU-hotplug read-side locking wrapper. It maps to `cpus_read_lock/unlock()` on newer kernels and `get_online_cpus/put_online_cpus()` on older ones.
This header centralizes one compatibility split and is likely used around CPU iteration or hotplug-sensitive operations. Risk is mostly around matching the correct lock/unlock pair in callers.

## `sources/lttng-modules/include/wrapper/fdtable.h`
Compatibility wrapper around fd lookup and close-on-exec queries. It selects different implementations of `lttng_lookup_fdget_rcu()` and `lttng_close_on_exec()` based on kernel version.
Important details are the migration from `fcheck`/`lookup_fd_rcu` to `lookup_fdget_rcu` and finally `fget_raw` on 6.13+, plus the `files_fdtable()` difference before 6.10. Risks are file lifetime/refcount correctness and subtle API semantic changes across versions.

## `sources/lttng-modules/include/wrapper/file_ref.h`
Wrapper for file reference counting across the new `file_ref` API boundary in kernel 6.13. On new kernels it uses `file_ref_get/put`; older kernels fall back to direct `f_count` manipulation.
Important symbols are `lttng_file_ref_get` and `lttng_file_ref_put`. Risk is that the pre-6.13 fallback ignores saturation/edge semantics of the newer API and always returns `true`.

## `sources/lttng-modules/include/wrapper/fs.h`
Compatibility wrapper for `kernel_read()`. It preserves a stable `lttng_kernel_read(file, buf, count, pos)` signature while handling the older by-value-position kernel API.
Study note: the older branch manually advances `*pos` after a successful read, which callers rely on for uniform behavior. Low complexity, but ABI drift is the whole purpose.

## `sources/lttng-modules/include/wrapper/ibt.h`
x86-only helper for temporarily disabling CET indirect-branch tracking around indirect calls that may need it. It saves/restores interrupt state and the `MSR_IA32_S_CET` IBT bit.
Important symbols are `wrapper_irq_ibt_save` and `wrapper_irq_ibt_restore`, with no-op fallbacks when `CONFIG_X86_KERNEL_IBT` is absent. Risks are architecture specificity and the need to avoid CPU migration while the MSR is altered.

## `sources/lttng-modules/include/wrapper/inline_memcpy.h`
Very small compatibility shim that defines `inline_memcpy` as `memcpy` if no arch-specific inline version exists. It supports the optimized backend copy path.
No major risks beyond whichever semantics the architecture/kernel expose for `inline_memcpy`.

## `sources/lttng-modules/include/wrapper/irqdesc.h`
Declaration wrapper for `irq_to_desc()` access, plus a canary function to force compile-time visibility checks. The actual wrapper implementation is elsewhere.
Purpose is compatibility and optional kallsyms-based indirection, though only the prototype is visible here. Study note: the canary pattern appears in several wrapper headers.

## `sources/lttng-modules/include/wrapper/irqflags.h`
Architecture-sensitive helper for determining whether interrupts were disabled in a saved register frame. It only has a real implementation on x86 and returns `-1` on other architectures.
Important symbol is `lttng_regs_irqs_disabled`. Integration role is likely probe-context classification; risk is that non-x86 callers only get “unknown,” so code must tolerate tri-state behavior.

## `sources/lttng-modules/include/wrapper/kallsyms.h`
Compatibility layer around symbol lookup, including special handling for ARM Thumb function pointers and PPC64 ABI constraints. It exposes `wrapper_kallsyms_lookup_name`, `kallsyms_lookup_funcptr`, and `kallsyms_lookup_dataptr`.
Important configuration is the hard requirement for `CONFIG_KALLSYMS_ALL` on PPC64 ABIv1. Integration role is broad because many wrappers dynamically fetch unexported kernel symbols. Risks are runtime lookup failure and architecture-specific callable-address adjustments.

## `sources/lttng-modules/include/wrapper/kprobes.h`
Thin kprobe/kretprobe compatibility wrapper. It normalizes access to the parent `kretprobe` and the recorded return address across kernel versions.
Symbols are `lttng_get_kretprobe` and `lttng_get_kretprobe_retaddr`. This is a focused ABI-stability shim with low local complexity.

## `sources/lttng-modules/include/wrapper/kref.h`
Backfill for safe-ish `kref_get` behavior. On newer kernels it simply calls `kref_get`; on older kernels it uses `atomic_add_unless` to avoid overflow.
Important symbol is `lttng_kref_get`. The header comments note GPL derivation from kernel list/RCU code, which matters for licensing context but not behavior.

## `sources/lttng-modules/include/wrapper/kvm-x86.h`
Optional x86 KVM wrapper for extracting exit information and segment bases through `kvm_x86_ops` on newer kernels. It relies on `CONFIG_KALLSYMS_ALL` and lazy symbol lookup.
Important symbols are `lttng_kvm_x86_get_exit_info`, `lttng_kvm_x86_get_segment_base`, and the compile-time canary for `kvm_x86_ops`. Risks are runtime symbol absence and global static caching of the looked-up ops pointer.

## `sources/lttng-modules/include/wrapper/limits.h`
Backfill header for various numeric limit macros not always provided by the kernel headers. It defines `SIZE_MAX`, `PHYS_ADDR_MAX`, integer min/max constants, and `SSIZE_MAX`.
This is support infrastructure for portability. Low risk, but these macros are ABI-significant when used in bounds checks.

## `sources/lttng-modules/include/wrapper/list.h`
RCU/list helper macros derived from older kernel list code. It adds raw-access helpers and safe iteration wrappers for hlist traversal without tracing/debug overhead.
Important symbols are `lttng_hlist_first_rcu`, `lttng_hlist_entry_safe`, `lttng_hlist_for_each_entry`, and `lttng_hlist_for_each_entry_safe`. Integration role is to support lockless traversal in tracing-sensitive contexts.

## `sources/lttng-modules/include/wrapper/mm.h`
Memory-management compatibility helpers. It normalizes setting `vm_flags` and exposes `wrapper_check_enough_free_pages()` using `si_mem_available()` when possible, otherwise returning `true`.
Important symbols are `wrapper_vm_flags_set` and `wrapper_check_enough_free_pages`. Risk is conservative behavior on old kernels: the fallback cannot actually verify memory pressure.

## `sources/lttng-modules/include/wrapper/objtool.h`
Compatibility layer for objtool/frame annotations. It conditionally includes the right kernel header and normalizes `LTTNG_STACK_FRAME_NON_STANDARD(func)`.
This is primarily build/tooling support for special stack-frame functions. Low runtime relevance, but important for objtool/unwinder correctness.

## `sources/lttng-modules/include/wrapper/page_alloc.h`
Wrapper around pageblock migration-type helpers whose export/API changed across kernels. It conditionally redefines `get_pfnblock_flags_mask` or `get_pfnblock_migratetype` to wrapper implementations and exposes init hooks.
Important configuration is heavy version gating and dependence on `CONFIG_KALLSYMS`. Risks are macro interposition side effects and runtime lookup/init failure if the underlying kernel symbol is unavailable.

## `sources/lttng-modules/include/wrapper/poll.h`
Tiny wrapper that defines `poll_wait_set_exclusive(poll_table)` as a no-op. The comment explicitly notes the resulting thundering-herd possibility.
Integration role is compatibility with kernels/interfaces expecting that helper. Risk is intentional: no exclusivity means more wakeups under heavy reader contention.

## `sources/lttng-modules/include/wrapper/random.h`
Declaration-only wrapper for boot ID retrieval, exposing `wrapper_get_bootid()` and `BOOT_ID_LEN`. It depends on clock definitions for UUID string size.
Its role is support for default trace-clock UUID generation. Implementation is not shown.

## `sources/lttng-modules/include/wrapper/rcu.h`
RCU access/traversal compatibility wrapper. It defines `lttng_rcu_dereference` and lightweight list/hlist iteration macros that avoid extra RCU tracing/debug instrumentation.
Important symbols are `lttng_list_entry_rcu`, `lttng_list_for_each_entry_rcu`, and `lttng_hlist_for_each_entry_rcu`. Integration role is critical in tracing paths where normal RCU helpers may recurse or add noise.

## `sources/lttng-modules/include/wrapper/sched.h`
Scheduler-state compatibility wrapper. It normalizes task state access and “is running” checks across the `task->__state` transition.
Symbols are `lttng_get_task_state` and `lttng_task_is_running`. Risk is semantic drift if task-state definitions change again in future kernels.

## `sources/lttng-modules/include/wrapper/stdarg.h`
Simple include shim choosing `linux/stdarg.h` on newer kernels and plain `stdarg.h` otherwise. It exists to keep variadic code building across kernel header changes.
Low complexity, purely build compatibility.

## `sources/lttng-modules/include/wrapper/syscall.h`
Syscall argument extraction compatibility wrapper. It exposes a uniform `lttng_syscall_get_arguments()` over kernels that changed the `syscall_get_arguments` signature.
Important symbols are `LTTNG_SYSCALL_NR_ARGS` and the wrapper function/macro. Integration role is probe support for syscall tracing.

## `sources/lttng-modules/include/wrapper/timer.h`
Timer API compatibility layer spanning several kernel timer API generations. It normalizes deletion, container-of access, pinned-timer setup, and `mod_timer` behavior.
Important symbols are `lttng_timer_delete_sync`, `lttng_timer_container_of`, `lttng_mod_timer_pinned`, `lttng_timer_setup`, `LTTNG_TIMER_FUNC_ARG_TYPE`, and `LTTNG_TIMER_PINNED`. Risks are API-era branching complexity and the subtle pinned-timer semantic shifts called out in the comments.

## `sources/lttng-modules/include/wrapper/trace-clock.h`
Trace-clock abstraction over kernel trace clock or a fallback monotonic clock. It provides read/freq/uuid/name/description accessors, bootstraps an NMI-safe fast path on some 64-bit kernels, and falls back to non-NMI-safe `ktime_get()` otherwise.
Important symbols are `trace_clock_read64`, `trace_clock_freq`, `trace_clock_uuid`, `trace_clock_name`, `trace_clock_description`, the global `lttng_trace_clock`, and per-CPU `lttng_last_timestamp` under `LTTNG_USE_NMI_SAFE_CLOCK`. Risks are clock monotonicity under concurrency, NMI limitations on fallback kernels, and subtle kernel-version exclusions for known broken fast-clock implementations.

## `sources/lttng-modules/include/wrapper/tracepoint.h`
Compatibility wrapper around kernel tracepoint declaration/definition macros and tracepoint pointer dereference. It handles the `DECLARE_TRACE_EVENT` split introduced in kernel 6.16 and the `DEFINE_TRACE` signature change in 5.10.
Important symbols are `LTTNG_DECLARE_TRACE_EVENT`, `LTTNG_DEFINE_TRACE`, and `lttng_tracepoint_ptr_deref`. Integration role is foundational for the LTTng tracepoint declaration macros.

## `sources/lttng-modules/include/wrapper/types.h`
Single-purpose type helper defining `LTTNG_SIZE_MAX`. It is a tiny portability header.
No visible dependencies or logic beyond the macro.

## `sources/lttng-modules/include/wrapper/uaccess.h`
User-access compatibility wrapper. It normalizes `access_ok` calling convention, backfills `copy_struct_from_user` on older kernels, and supplies `lttng_check_zeroed_user()` plus aligned-byte-mask logic via `wrapper/bitops.h`.
Important symbols are `lttng_access_ok`, `lttng_copy_struct_from_user`, and the older-kernel `lttng_check_zeroed_user` implementation. Risks are subtle ABI-validation behavior differences across kernels and the need to correctly reject oversized non-zero trailing user structs.

## `sources/lttng-modules/include/wrapper/uuid.h`
UUID/GUID compatibility wrapper. It normalizes GUID generation across the switch from `uuid_le_gen` to `guid_gen` and aliases `guid_t` on older kernels.
Important symbol is `lttng_guid_gen`. This is a small portability shim with low local complexity.
