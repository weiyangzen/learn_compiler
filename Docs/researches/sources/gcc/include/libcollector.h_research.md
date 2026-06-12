# Research: sources/gcc/include/libcollector.h

## Purpose
This header exposes the user-callable C and C++ profiling hooks for Oracle's `libcollector`. It is a thin instrumentation interface for recording samples, pausing and resuming collection, managing experiment lifetime, and registering dynamically loaded functions with line tables.

## Important APIs/data structures
- `Lineno`: a small metadata struct carrying `offset` and `lineno` pairs for dynamically loaded function line tables.
- Sampling and experiment control APIs:
  - `collector_sample`
  - `collector_pause`
  - `collector_resume`
  - `collector_thread_pause`
  - `collector_thread_resume`
  - `collector_terminate_expt`
- Dynamic code registration APIs:
  - `collector_func_load`
  - `collector_func_unload`
- All declared entrypoints are also redeclared as weak symbols via `__attribute__((weak))`, allowing callers to link instrumentation points even when the collector runtime is absent.
- The macro layer at the end rewrites direct calls into guarded expressions that test symbol availability before invoking the weak symbol.

## Control flow
The header has no implementation logic beyond the convenience macros, so control flow is mostly consumer-driven. Client code includes the header and emits macro calls such as `collector_sample("phase")`; the macro checks whether the weak symbol resolved non-null and, if so, calls into the runtime. Dynamic function registration follows the same pattern: when a JIT or loader discovers code, it can call `collector_func_load` with symbol, address, size, and optional line mapping data, and later unregister via `collector_func_unload`.

## Dependencies
- Uses only built-in C types plus `__attribute__((weak))`.
- Wrapped in `extern "C"` for C++ compatibility.
- Depends on a runtime that exports the corresponding collector symbols for the weak references to become active.
- There are no includes in this header, so it intentionally keeps its ABI surface minimal.

## Integration points
This file is the integration boundary between instrumented application code and the collector runtime. The dynamic function load/unload hooks are especially important for JITs, plugin hosts, or runtimes that want profiler symbolization without static binaries. The per-thread pause and resume entrypoints suggest integration with thread schedulers or runtime subsystems that need to suppress profiling noise in selected regions.

## Risks
- The macro layer contains obvious syntax hazards: `collector_resume()` is missing a closing parenthesis in the macro body, and `collector_func_load(...)` appears to be missing an opening parenthesis before the ternary expression. As written, those macros look capable of breaking compilation.
- Because the macros use the same identifier as the function declaration, debugging macro-expanded code can be awkward.
- Weak-symbol probing is non-portable outside toolchains that support the GCC attribute model.
- The header offers no versioning, feature negotiation, or argument validation contract beyond comments, so ABI drift would be hard to detect at compile time.

## Test/build signals
The weak declarations are a build-time signal that callers are expected to compile successfully even without the runtime library. Conversely, the malformed macros are a strong negative signal and should be caught quickly by any translation unit that actually expands them. There are no tests, inline assertions, or compile-time guards beyond the include guard and C++ linkage wrapper.
