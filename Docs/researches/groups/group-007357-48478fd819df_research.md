## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml`

Purpose: ABI snapshot for the `liblttng-ust-pthread-wrapper.so.0` wrapper built from `liblttng-ust-libc-wrapper/lttng-ust-pthread.c`. The visible API is an interposition layer over `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`, plus exported tracepoint/provider objects from `ust_pthread.h`.

Important symbols/configuration: exported functions are exactly `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`. Exported variables are `__tracepoint_lttng_ust_pthread___pthread_mutex_lock_req`, `..._lock_acq`, `..._trylock`, `..._unlock`, and `__tracepoint_provider_lttng_ust_pthread`. The ABI includes the full x86_64 glibc layout for `pthread_mutex_t` as a 40-byte union over `__pthread_mutex_s`, so this XML is architecture- and libc-layout-sensitive.

Dependencies: hard links to `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, plus `librt`, `libdl`, `libnuma`, and the ELF loader. The visible `tracepoint_dlopen` and `tracepoint_destructors_syms` globals show direct coupling to the shared tracepoint registration/destructor machinery in `tracepoint.h`.

Integration role: this library sits between application pthread mutex calls and the tracing runtime, emitting tracepoints around mutex operations while preserving the public pthread ABI. The split between `...lock_req` and `...lock_acq` suggests separate “request” and “acquired” events for blocking lock paths.

Risks: interposing core pthread functions is fragile around recursion, deadlock, symbol-resolution order, and loader-time behavior. The embedded `pthread_mutex_t` layout means ABI snapshots are not portable across architectures/libc variants. Visible coverage is narrow: only mutex lock/trylock/unlock are wrapped here.

Study notes: focus on `lttng_ust_tracepoint`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`, since those are the stable glue types repeated across libraries. The source references worth correlating are `lttng-ust-pthread.c` lines 36/65/92 and `ust_pthread.h` lines 35/42/50/58.

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`

Purpose: ABI snapshot for the Python tracing agent built from `liblttng-ust-python-agent/lttng_ust_python.c`. Its public surface is very small: one function, `py_tracepoint`, plus one tracepoint object and one provider-ref object.

Important symbols/configuration: `py_tracepoint(const char *asctime, const char *msg, const char *logger_name, const char *funcName, unsigned int lineno, unsigned int int_loglevel, unsigned int thread, const char *threadName)` is the only exported function. Exported variables are `__tracepoint_lttng_python___event` and `__tracepoint_provider_lttng_python`, both declared from `lttng_ust_python.h`. The tracepoint carrier types are the same shared `lttng_ust_tracepoint` / `tracepoint_dlopen` / destructor-symbol structs seen elsewhere.

Dependencies: depends on `liblttng-ust.so.0` and `liblttng-ust-tracepoint.so.0` plus the same runtime stack as other UST components: `libpthread`, `libc`, `librt`, `libdl`, `libnuma`, `liburcu-bp`, and `liburcu-cds`.

Integration role: this library appears to adapt Python logging/runtime metadata into a single LTTng UST event stream named `lttng_python:event`. The function signature shows the event payload shape directly: timestamp string, message, logger/function names, line number, log level, thread id, and thread name.

Risks: the ABI is string-heavy and exposes ownership/lifetime ambiguity for all `const char *` inputs; callers must ensure pointers remain valid during event emission. `unsigned int thread` and `unsigned int lineno` hard-code width assumptions into the exported boundary. Only one event tracepoint is visible, so schema evolution pressure concentrates on this single payload.

Study notes: compare this file with the pthread wrapper and tracepoint runtime to see the common provider/tracepoint registration model. The most useful source anchors are `lttng_ust_python.c` line 27 and `lttng_ust_python.h` line 27.

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml`

Purpose: ABI snapshot for the shared tracepoint runtime itself, primarily from `liblttng-ust/tracepoint.c`, with additional signal-safe formatting/output support compiled from the `snprintf/` subtree. This is the core registration, update, destructor-control, and safe logging library used by higher-level agent/wrapper libraries.

Important symbols/configuration: the main exported control surface is `__tracepoint_probe_register`, `__tracepoint_probe_unregister`, queue-release variants, `tracepoint_probe_register_noupdate`, `tracepoint_probe_unregister_noupdate`, `tracepoint_probe_update_all`, `tracepoint_register_lib`, `tracepoint_unregister_lib`, and `tracepoint_set_new_tracepoint_cb`. Lifecycle/control exports include `init_tracepoint`, `exit_tracepoint`, `tp_rcu_read_lock_bp`, `tp_rcu_read_unlock_bp`, `tp_rcu_dereference_sym_bp`, `tp_disable_destructors`, and `tp_get_destructors_state`. Global state includes weak `__tracepoints__disable_destructors` and volatile `ust_loglevel` from `usterr-signal-safe.h`.

Dependencies: unlike the other two libraries, this soname does not depend on `liblttng-ust.so.0`; it looks like a lower-level substrate. It depends on `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`. The visible RCU bridge exports and `tracepoint_dlopen`/destructor structs show that dynamic registration and deferred reclamation are central concerns.

Integration role: this library is the ABI hub that provider libraries rely on for registering static tracepoint tables (`lttng_ust_tracepoint * const *`) and runtime probes (`void (*)()` plus `data` and `signature`). The repeated `lttng_ust_tracepoint` layout is crucial: `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and 16 bytes of padding define the shared in-memory contract across providers.

Risks: this ABI mixes user-visible tracepoint registration with low-level synchronization and destructor control, so ordering bugs are a major concern. The weak destructor-disable symbol means behavior can change depending on link composition. The safe I/O layer reimplements `fflush`, `fvwrite`, `vfprintf`, `vsnprintf`, `mbrtowc`, and retrying `write/send`; those replacements are ABI-relevant and could diverge from libc semantics under edge cases.

Study notes: split the file mentally into two subsystems. `tracepoint.c` is the registration/RCU/destructor core; the `snprintf/` sources provide signal-safe logging utilities (`ust_safe_fflush`, `ust_safe_mbrtowc`, `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `patient_write`, `patient_send`, `init_usterr`). The most important source anchors are `tracepoint.c` lines 619-920 for probe/library registration and 968-1023 for init/exit/RCU/destructor helpers.
