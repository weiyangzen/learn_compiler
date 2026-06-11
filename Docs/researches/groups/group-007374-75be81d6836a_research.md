## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-interpreter.c`
- Purpose: runtime executor for LTTng UST filter/capture bytecode. It evaluates stack-based ops against event payload/context data and returns filter accept/reject or a captured value.
- Important symbols: `lttng_bytecode_interpret`, `lttng_bytecode_interpret_error`, `context_get_index`, `dynamic_get_index`, `dynamic_load_field`, `lttng_bytecode_interpret_format_output`, `stack_strcmp`, `stack_star_glob_match`. The `START_OP`/`OP`/`PO` macros build either a switch interpreter or computed-goto dispatch table.
- Dependencies: `lttng-bytecode.h` stack/register/object types; `lttng/ust-events.h` type metadata; `events.h` runtime/context/event structures; `strutils_star_glob_match`; endian helpers `lttng_ust_bswap_*`; RCU access to `*ust_bytecode->pctx`.
- Integration role: consumes bytecode already relocated/validated/specialized by companion files. `lttng_ust_interpret_event_filter` walks linked filter runtimes on an event and stops on first accept.
- Risks: many ops intentionally unsupported (`MUL`, `DIV`, `PLUS`, etc.); nested structs/variants are rejected; blobs in context are unsupported; capture output relies on pointer/object metadata being preserved correctly; unspecialized field loads with reverse byte order fall back to `dynamic_load_field`, but specialized fast-path loads skip byte swapping and therefore depend on specialization decisions.
- Study notes: string handling distinguishes plain literals, glob literals, and runtime strings; `parse_char` treats `*` as wildcard only for plain literals; filter `RETURN` accepts numeric truthiness, while capture `RETURN` allows `DOUBLE/STRING/PTR` and later formats them into `lttng_interpreter_output`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-specialize.c`
- Purpose: post-validation rewrite pass that turns generic bytecode into faster, type-specific instructions and materializes lookup metadata into `runtime->data`.
- Important symbols: `bytecode_reserve_data`, `bytecode_push_data`, `specialize_load_field`, `specialize_get_index`, `specialize_context_lookup`, `specialize_app_context_lookup`, `specialize_payload_lookup`, `specialize_load_object`, `lttng_bytecode_specialize`.
- Dependencies: event/context type introspection from `lttng/ust-events.h`; runtime scratch storage from `struct bytecode_runtime`; app-context insertion via `lttng_ust_add_app_context_to_ctx_rcu`; alignment helpers and allocation utilities.
- Integration role: bridges generic symbolic bytecode and the interpreter’s fast paths. It rewrites `GET_SYMBOL` into `GET_INDEX_U16`, `LOAD_FIELD` into typed `LOAD_FIELD_*`, and comparator ops into typed variants when stack types are known.
- Risks: root-index lookup is still rejected for `LOAD_ROOT_*` in `specialize_get_index`; nested structs/variants remain unsupported; byte-order specialization only picks direct typed loads when `rev_bo` is false, otherwise the interpreter must use the generic load path; app-context specialization mutates the context set as a side effect.
- Study notes: `runtime->data` stores `bytecode_get_index_data` records referenced by rewritten index ops. The vstack here is type-only analysis, not value execution.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-validator.c`
- Purpose: structural and type-flow validator for incoming bytecode before specialization/execution.
- Important symbols: `bytecode_validate_overflow`, `validate_instruction_context`, `validate_instruction_all_contexts`, `validate_load`, `exec_insn`, `merge_point_add_check`, `merge_points_compare`, `lttng_bytecode_validate_load`, `lttng_bytecode_validate`.
- Dependencies: `lttng-bytecode.h` vstack model; `rculfhash.h` for merge-point tracking across short-circuit branches; `common/hash.h` for merge-point hashing; relocation string checks via `validate_get_symbol`.
- Integration role: first pass rejects malformed lengths, bad string immediates, unexpected specialized opcodes, invalid type combinations, backward jumps, and inconsistent stack state at logical merge points.
- Risks: validator intentionally accepts some dynamic/unknown typing, so later specialization/interpreter phases still need runtime checks; hash seed is process-global and lazily initialized, though use is single-threaded per comment; logical-flow correctness depends on merge-point bookkeeping being complete.
- Study notes: `validate_load` is stricter than full validation because it rejects already-specialized load/context ops on input; `exec_insn` symbolically executes bytecode to evolve the stack and to register merge points for `AND`/`OR`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.c`
- Purpose: bytecode linking/orchestration layer. It copies user-provided bytecode into runtime form, applies relocations, validates, specializes, and hooks the interpreter into event/enabler runtime lists.
- Important symbols: `opnames`/`lttng_bytecode_print_op`, `apply_field_reloc`, `apply_context_reloc`, `apply_reloc`, `link_bytecode`, `lttng_bytecode_sync_state`, `lttng_enabler_link_bytecode`, `lttng_free_event_filter_runtime`.
- Dependencies: event descriptors and context lists from `events.h`; validator/specializer/interpreter entry points from `lttng-bytecode.h`; app-context helper `lttng_ust_add_app_context_to_ctx_rcu`; RCU list operations.
- Integration role: central assembly pipeline for filter/capture programs attached to events. It also orders linked runtimes by `seqnum`.
- Risks: relocation logic only supports a narrow set of opcode kinds; field-offset computation is ABI-sensitive and depends on exact stack layout conventions; failed links are still inserted with `interpreter_func = lttng_bytecode_interpret_error`, so callers must tolerate runtimes that always fail.
- Study notes: relocation table layout is `uint16_t reloc_offset` plus NUL-terminated name strings starting at `bc.reloc_offset`; validation occurs twice, first on raw load ops and then on relocated code before specialization.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.h`
- Purpose: shared ABI/internal definitions for bytecode runtime, interpreter/validator/specializer stacks, object typing, and interpreter output.
- Important symbols: `struct bytecode_runtime`, `enum entry_type`, `enum load_type`, `enum object_type`, `struct bytecode_get_index_data`, `struct vstack`, `struct estack`, `struct lttng_interpreter_output`, stack helpers/macros (`vstack_*`, `estack_*`), `BYTECODE_MAX_DATA_LEN`, `INTERPRETER_STACK_LEN`.
- Dependencies: `bytecode.h` for opcode/instruction structs, `lttng/ust-events.h` for type metadata, `events.h` for runtime/event structs, logging macros.
- Integration role: contract between all bytecode phases. `vstack` carries type information during validation/specialization; `estack` carries actual runtime values/pointers during interpretation.
- Risks: `estack_push/pop` macros rely on alias registers `ax/bx` and fixed dummy slots, so off-by-one bugs are easy if reused incorrectly; `INTERPRETER_STACK_LEN` is small and hard-coded; many helper macros assume assertions remain meaningful during development.
- Study notes: object typing separates pointer targets (`OBJECT_TYPE_*`) from register categories (`REG_*`); capture output supports integer, enum, double, string, sequence, and blob types.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-cgroup-ns.c`
- Purpose: exposes the current cgroup namespace inode as an event context field.
- Important symbols: TLS cache `cached_cgroup_ns`, `get_cgroup_ns`, `lttng_context_cgroup_ns_reset`, static `ctx_field`, `lttng_add_cgroup_ns_to_ctx`, `lttng_ust_cgroup_ns_init_thread`.
- Dependencies: `/proc/thread-self/ns/cgroup` or `/proc/self/task/<tid>/ns/cgroup`; URCU TLS; ring-buffer context APIs; `common/ns.h` constants.
- Integration role: plugs into the generic context system via `lttng_ust_context_append`; `get_value` makes it usable by bytecode context reads too.
- Risks: cache must be reset when namespace membership changes; fallback path depends on procfs availability; failures cache `NS_INO_UNAVAILABLE` until reset.
- Study notes: per-thread TLS is appropriate because cgroup namespace can vary by thread.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-cpu-id.c`
- Purpose: adds a `cpu_id` context reporting the current CPU.
- Important symbols: `cpu_id_get_size`, `cpu_id_record`, `cpu_id_get_value`, static `ctx_field`, `lttng_add_cpu_id_to_ctx`.
- Dependencies: `common/getcpu.h` for `lttng_ust_get_cpu`; ring-buffer context APIs.
- Integration role: simple built-in numeric context consumable in metadata, event recording, and bytecode filters.
- Risks: file comment explicitly notes the value is statistical because threads may migrate during probe execution.
- Study notes: encoded as signed `int` in metadata and returned as `s64` for context value.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-ip.c`
- Purpose: records instruction pointer from the probe context.
- Important symbols: `ip_record`, `ip_get_value`, static `ctx_field`, `lttng_add_ip_to_ctx`.
- Dependencies: `probe_ctx->ip`; ring-buffer context APIs.
- Integration role: built-in context exposing probe call-site address as integer metadata.
- Risks: pointer width/signedness are architecture-dependent; consumers must treat this as an address, not a stable symbolized value.
- Study notes: recording writes raw `void *`, while `get_value` casts to `unsigned long`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-ipc-ns.c`
- Purpose: exposes the current IPC namespace inode as context.
- Important symbols: TLS `cached_ipc_ns`, `get_ipc_ns`, `lttng_context_ipc_ns_reset`, `lttng_ust_ipc_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, thread ID fallback via `lttng_gettid`, URCU TLS.
- Integration role: same pattern as other namespace contexts, with `get_value` feeding bytecode lookups.
- Risks: stale cached `NS_INO_UNAVAILABLE` until reset; procfs absence degrades permanently for the thread until reset.
- Study notes: uses per-thread cache because IPC namespace can change via `setns`/`clone`/`unshare`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-mnt-ns.c`
- Purpose: exposes mount namespace inode.
- Important symbols: process-global `cached_mnt_ns`, `get_mnt_ns`, `lttng_context_mnt_ns_reset`, static `ctx_field`, `lttng_add_mnt_ns_to_ctx`.
- Dependencies: `/proc/self/ns/mnt`; ring-buffer context APIs; `common/ns.h`.
- Integration role: built-in namespace context added to session/event contexts.
- Risks: cache is process-global, so correctness assumes mount namespace is effectively process-wide for this tracer usage; unavailable procfs caches a zero sentinel.
- Study notes: unlike thread-scoped namespace files, no TLS is used here.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-net-ns.c`
- Purpose: exposes network namespace inode.
- Important symbols: TLS `cached_net_ns`, `get_net_ns`, `lttng_context_net_ns_reset`, `lttng_ust_net_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace lookup, `lttng_gettid`, URCU TLS.
- Integration role: standard namespace context with bytecode-visible `get_value`.
- Risks: same cache staleness/fallback concerns as other thread-scoped namespace contexts.
- Study notes: probes `/proc/thread-self/ns/net` first, then older `/proc/self/task/<tid>/ns/net`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-perf-counters.c`
- Purpose: integrates Linux perf counters as dynamic event contexts, with per-thread state and x86 `rdpmc` fast path when available.
- Important symbols: `struct lttng_perf_counter_field`, `struct lttng_perf_counter_thread_field`, `lttng_perf_lock/unlock`, `read_perf_counter_syscall`, `arch_read_perf_counter`, `setup_perf`, `get_thread_field`, `wrapper_perf_counter_read`, `lttng_add_perf_counter_to_ctx`, `lttng_perf_counter_init/exit`.
- Dependencies: `perf_event_open` syscall, `perf_event_mmap_page`, mmap/munmap, pthread TLS key destructors, URCU TLS nesting guard, ring-buffer context APIs.
- Integration role: dynamically allocates a context field for a named perf event and keeps per-thread perf FDs/mappings aligned with tracing threads and teardown.
- Risks: high complexity around signal masking, cancellation state, and nested locks; failure modes degrade to zero counts or `-ENODEV`; teardown correctness depends on UST lock + perf lock ordering; fast path is arch-specific and conditional on kernel support bits.
- Study notes: provider stores `event_field->type` as a shared static `uint64_t` integer type; the x86 path closes the FD after mapping if `rdpmc` is usable, otherwise keeps FD open for `read()` fallback.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-pid-ns.c`
- Purpose: exposes PID namespace inode.
- Important symbols: process-global `cached_pid_ns`, `get_pid_ns`, `lttng_context_pid_ns_reset`, static `ctx_field`.
- Dependencies: `/proc/self/ns/pid`; ring-buffer context APIs.
- Integration role: numeric built-in context usable by metadata/filters.
- Risks: cache assumes process-wide namespace identity; failures are cached until reset.
- Study notes: comments explain PID namespace changes only across fork/clone-related transitions.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-procname.c`
- Purpose: exposes thread/process name as a fixed-size text array context, with TLS caching and limited recursion protection.
- Important symbols: TLS `cached_procname`, `procname_nesting`, `wrapper_getprocname`, `lttng_ust_context_procname_reset`, static `ctx_field`, `lttng_ust_procname_init_thread`.
- Dependencies: `lttng_pthread_getname_np`, URCU TLS, `LTTNG_UST_ABI_PROCNAME_LEN`.
- Integration role: built-in string context recorded directly as a fixed-length char array and returned as `value->u.str` for context consumers.
- Risks: cache is stale if name changes after first use unless reset is called; recursion guard only supports nesting depth 2 and otherwise returns `"<unknown>"`.
- Study notes: reset order deliberately clears both cache layers and nesting counters; `get_size` is constant because metadata type is a fixed-length text array.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-provider.c`
- Purpose: registry and glue layer for application-defined `$app.*` context providers.
- Important symbols: `struct lttng_ust_registered_context_provider`, `lookup_provider_by_name`, `lttng_ust_context_provider_register`, `lttng_ust_context_provider_unregister`, `lttng_ust_add_app_context_to_ctx_rcu`, `app_context_destroy`.
- Dependencies: hash table via `cds_hlist_*` and `jhash`; UST global lock; dummy provider callbacks; session/event-notifier provider registration hooks.
- Integration role: lets external providers register callbacks, then materializes app contexts into `struct lttng_ust_ctx` as dynamic-typed fields. Bytecode specialization/linking relies on this for `$app.*` lookups.
- Risks: provider matching uses prefix before first `:` and `strncmp` with provider name length semantics, so naming discipline matters; contexts may be added even when provider is absent, yielding dummy behavior until provider registers.
- Study notes: all provider names must start with `$app.` and cannot themselves contain `:`; added app contexts use a shared `lttng_ust_type_dynamic` descriptor.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-pthread-id.c`
- Purpose: exposes `pthread_self()` as a context field.
- Important symbols: `pthread_id_record`, `pthread_id_get_value`, static `ctx_field`, `lttng_add_pthread_id_to_ctx`.
- Dependencies: pthread API; ring-buffer context APIs.
- Integration role: lightweight built-in context for tracing userspace thread library identity.
- Risks: `pthread_t` is cast to `unsigned long`, so portability depends on platform representation fitting that cast.
- Study notes: metadata declares base-10 integer with width `sizeof(unsigned long)`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-time-ns.c`
- Purpose: exposes time namespace inode.
- Important symbols: TLS `cached_time_ns`, `get_time_ns`, `lttng_context_time_ns_reset`, `lttng_ust_time_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, `lttng_gettid`, URCU TLS.
- Integration role: built-in namespace context with normal `get_size`/`record`/`get_value` callbacks.
- Risks: same thread-local cache staleness pattern as other namespace contexts; comments note time namespace membership changes differently from most others.
- Study notes: probes `/proc/thread-self/ns/time` first for newer kernels.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-user-ns.c`
- Purpose: exposes user namespace inode.
- Important symbols: process-global `cached_user_ns`, `get_user_ns`, `lttng_context_user_ns_reset`, static `ctx_field`.
- Dependencies: `/proc/self/ns/user`; ring-buffer context APIs.
- Integration role: standard numeric namespace context.
- Risks: process-global cache assumes one relevant value per process lifetime between resets.
- Study notes: unlike cgroup/net/ipc/time/uts, this file does not use TLS.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-uts-ns.c`
- Purpose: exposes UTS namespace inode.
- Important symbols: TLS `cached_uts_ns`, `get_uts_ns`, `lttng_context_uts_ns_reset`, `lttng_ust_uts_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, thread ID fallback, URCU TLS.
- Integration role: standard thread-scoped namespace context usable in filters/captures.
- Risks: cached failure/unavailable values persist until reset; relies on procfs namespace files.
- Study notes: follows the same implementation template as `ipc_ns`, `net_ns`, `time_ns`, and `cgroup_ns`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vegid.c`
- Purpose: exposes effective group ID with caching.
- Important symbols: `cached_vegid`, `get_vegid`, `lttng_context_vegid_reset`, static `ctx_field`.
- Dependencies: `getegid`, `common/creds.h` sentinels, ring-buffer context APIs.
- Integration role: built-in credential context for events and bytecode.
- Risks: cache is process-global and must be reset after credential changes; comments rely on NPTL semantics to justify process-wide caching.
- Study notes: unlike namespace contexts, no procfs or TLS is needed.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-veuid.c`
- Purpose: exposes effective user ID with caching.
- Important symbols: `cached_veuid`, `get_veuid`, `lttng_context_veuid_reset`, static `ctx_field`.
- Dependencies: `geteuid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: same process-global cache/reset assumptions as `vegid`.
- Study notes: `get_value` writes the UID into `u64`, not `s64`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vgid.c`
- Purpose: exposes real group ID with caching.
- Important symbols: `cached_vgid`, `get_vgid`, `lttng_context_vgid_reset`, static `ctx_field`.
- Dependencies: `getgid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: the cache check uses `cached_vgid` rather than the local snapshot `vgid`, which is subtle and worth scrutiny under concurrent resets/updates; otherwise same stale-cache assumptions as other credential contexts.
- Study notes: comment mentions UID-changing syscalls, but the field itself tracks GID.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vpid.c`
- Purpose: exposes virtual/process PID with simple caching.
- Important symbols: `cached_vpid`, `wrapper_getvpid`, `lttng_context_vpid_reset`, static `ctx_field`.
- Dependencies: `getpid`, ring-buffer context APIs.
- Integration role: standard PID context, returned as signed numeric value.
- Risks: cache must be reset after fork/clone because child PID differs.
- Study notes: cache sentinel is `0`, assuming PID zero is not a valid userspace process PID.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsgid.c`
- Purpose: exposes saved set-group ID with caching.
- Important symbols: `cached_vsgid`, `get_vsgid`, `lttng_context_vsgid_reset`, static `ctx_field`.
- Dependencies: `getresgid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context for traces and filters.
- Risks: if `getresgid` fails, sentinel may remain cached and reported; cache-reset responsibility remains external.
- Study notes: unlike `vegid`/`vgid`, value acquisition requires a 3-ID syscall.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsuid.c`
- Purpose: exposes saved set-user ID with caching.
- Important symbols: `cached_vsuid`, `get_vsuid`, `lttng_context_vsuid_reset`, static `ctx_field`.
- Dependencies: `getresuid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: same as `vsgid`: failure leaves sentinel semantics, and reset discipline matters after credential changes.
- Study notes: returns via `u64` even though metadata type follows `uid_t`.

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vtid.c`
- Purpose: exposes thread ID with per-thread TLS caching.
- Important symbols: TLS `cached_vtid`, `wrapper_getvtid`, `lttng_context_vtid_reset`, `lttng_ust_vtid_init_thread`, static `ctx_field`.
- Dependencies: `lttng_gettid`, URCU TLS, ring-buffer context APIs.
- Integration role: thread-scoped built-in numeric context.
- Risks: child after fork must clear TLS cache; stale value persists otherwise.
- Study notes: this is the TID analogue to `vpid`, but TLS-backed because TID is inherently thread-specific.
