# Research: sources/gcc/libgcc/libgcov-profiler.c

## Purpose
Contains the lightweight counter-update routines that compiler instrumentation inserts into user code. These functions update interval, power-of-two, top-N, indirect-call, average, time, and bitwise-OR profiling counters, optionally using atomic primitives.

## Important APIs/data structures
- Profilers: `__gcov_interval_profiler`, `__gcov_pow2_profiler`, `__gcov_topn_values_profiler`, `__gcov_indirect_call_profiler_v4`, `__gcov_average_profiler`, `__gcov_ior_profiler`, plus `_atomic` variants.
- TLS tuple `__gcov_indirect_call` used to pair the current call target with its counter block.
- Hidden global `__gcov_time_profiler_counter`.
- Shared helper `__gcov_topn_values_profiler_body`.

## Control flow
Each profiler is intentionally tiny because instrumented code calls it often. Interval and power-of-two profilers map a value to one counter slot. Top-N and indirect-call profiling route through `gcov_topn_add_value`, with indirect-call profiling first confirming that the callee seen at the call site matches the current function pointer or descriptor. Average and IOR profilers update one or two aggregate counters. Atomic variants replace direct increments with relaxed atomic operations when supported.

## Dependencies
- `libgcov.h` for counter types, top-N helper logic, descriptor macros, and atomic capability macros.

## Integration points
- Called directly from compiler-generated profiling instrumentation.
- Merged later by `libgcov-merge.c` and serialized by `libgcov-driver.c`.

## Risks
- Fast-path code must remain very small and thread-safe enough for hot instrumentation sites.
- The "atomic top-N" path is only partially atomic, as the file comments note.
- Indirect-call profiling depends on TLS and target vtable-descriptor conventions.

## Test/build signals
- Build signal is feature-selected compilation through `L_gcov_*` macros.
- Runtime signals include sane counter growth under profiling and no crashes under multithreaded instrumented code when atomic support is enabled.
