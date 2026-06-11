## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml`

This ABI corpus describes the x86_64 ELF surface of the LTTng UST pthread wrapper library. Its visible purpose is `pthread` mutex interposition: it exports `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`, plus provider tracepoint objects for `lttng_ust_pthread` events (`__pthread_mutex_lock_req`, `__pthread_mutex_lock_acq`, `__pthread_mutex_trylock`, `__pthread_mutex_unlock`).

Important visible symbols/configuration:
- Soname is `liblttng-ust-pthread-wrapper.so.0`; source path is `lttng-ust-pthread.c` under `liblttng-ust-libc-wrapper`.
- It reuses the common LTTng UST tracepoint ABI types: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`.
- The provider reference symbol `__tracepoint_provider_lttng_ust_pthread` is exported as a global `int`.

Dependencies and integration role:
- Depends on `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `libpthread.so.0`, `liburcu-*`, `libnuma`, `libdl`, `librt`, and `libc`.
- This positions it as an instrumentation layer on top of the core LTTng tracepoint runtime, with direct integration into pthread mutex calls.

Risks and study notes:
- The ABI exposes `pthread_mutex_t` as the glibc union/struct layout (`__pthread_mutex_s`); that makes layout assumptions architecture/libc-specific and worth checking when comparing ABI across platforms or libc versions.
- Because the exported names are the canonical `pthread_mutex_*` symbols, interposition/load-order behavior is a likely compatibility risk area.
- For follow-up study, inspect `liblttng-ust-libc-wrapper/lttng-ust-pthread.c` and `ust_pthread.h` together: the XML shows only the wrapper entry points and tracepoint objects, not the call sequencing around lock request/acquire/unlock.

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`

This ABI corpus describes a small Python-facing agent library whose visible job is to publish Python event data into a single LTTng provider/event pair. The exported callable surface is only `py_tracepoint`.

Important visible symbols/configuration:
- Soname is `liblttng-ust-python-agent.so.0`; source path is `lttng_ust_python.c` under `liblttng-ust-python-agent`.
- `py_tracepoint` takes eight parameters: `asctime`, `msg`, `logger_name`, `funcName`, `lineno`, `int_loglevel`, `thread`, and `threadName`.
- It exports one tracepoint object, `__tracepoint_lttng_python___event`, and one provider ref, `__tracepoint_provider_lttng_python`.
- It uses the same shared LTTng tracepoint runtime structs (`lttng_ust_tracepoint*`, dlopen/destructor symbol tables) as other UST components.

Dependencies and integration role:
- Depends on `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `libpthread`, `liburcu-*`, `libnuma`, `libdl`, `librt`, and `libc`.
- No Python runtime library dependency is visible in this ABI file; from the visible surface alone, this looks like a C bridge that other Python-side code can call into.

Risks and study notes:
- The event schema is effectively encoded in the `py_tracepoint` signature; changing parameter order/types would be an ABI break.
- All text inputs are raw `const char *`; ownership, encoding, and nullability rules are not visible here, so callers must match the implementation contract in source.
- `lineno`, `int_loglevel`, and `thread` are all `unsigned int`, which is simple but constrains width and may matter for cross-language bindings.

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml`

This ABI corpus is the main tracepoint runtime surface. It combines two roles visible in the XML: core tracepoint registration/lifecycle management from `liblttng-ust/tracepoint.c`, and a bundled “safe stdio/snprintf” support layer from the `snprintf/` sources.

Important symbols/configuration:
- Soname is `liblttng-ust-tracepoint.so.0`.
- Core tracepoint exports include `__tracepoint_probe_register`, `__tracepoint_probe_unregister`, queue-release variants, `tracepoint_probe_register_noupdate`, `tracepoint_probe_unregister_noupdate`, `tracepoint_probe_update_all`, `tracepoint_register_lib`, `tracepoint_unregister_lib`, `tracepoint_set_new_tracepoint_cb`, `init_tracepoint`, and `exit_tracepoint`.
- Runtime control exports include `tp_rcu_read_lock_bp`, `tp_rcu_read_unlock_bp`, `tp_rcu_dereference_sym_bp`, `tp_disable_destructors`, `tp_get_destructors_state`, and weak global `__tracepoints__disable_destructors`.
- The safe I/O layer exports `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, `patient_write`, `patient_send`, plus lower-level helpers `__sflush`, `__sfvwrite`, and `__swsetup`.
- `ust_loglevel` is a volatile exported enum-backed global with values `UNKNOWN`, `NORMAL`, and `DEBUG`.

Dependencies and integration role:
- Depends on `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`.
- This library is clearly the shared substrate consumed by the pthread wrapper and Python agent: the common `tracepoint.h`/`tracepoint-types.h` structs and registration callbacks appear throughout all three ABI files.

Risks and study notes:
- The exported ABI is broad and includes many internal-looking `__*` symbols; that increases compatibility burden because consumers may bind to more than the intended public surface.
- Tracepoint registration APIs are tightly coupled to exact struct layouts for `lttng_ust_tracepoint` and probe arrays; ABI drift in those structs would be high impact.
- The bundled stdio-like layer exposes custom `LTTNG_UST_LFILE`/buffer types from `snprintf/various.h`; this is effectively a private libc-like ABI that merits careful review if reused outside the library.
- For study, separate `tracepoint.c` from the `snprintf/` subtree mentally: one manages probe/provider lifecycle and RCU/destructor hooks, the other provides signal-safe/logging-oriented formatting and patient write/send primitives.
