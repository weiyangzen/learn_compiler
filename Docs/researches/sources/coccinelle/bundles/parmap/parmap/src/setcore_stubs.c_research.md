# Research: sources/coccinelle/bundles/parmap/parmap/src/setcore_stubs.c

## Purpose
Implements Parmap's native CPU-affinity and core-count primitives across Linux, macOS, and Windows-capable code paths.

## Important APIs/Data Structures
- Helper `get_numcores`.
- OCaml-callable primitives `numcores` and `setcore`.
- Conditional compilation on `HAVE_DECL_SCHED_SETAFFINITY` and `HAVE_MACH_THREAD_POLICY_H`.

## Control Flow
`numcores` queries the system processor count. `setcore` normalizes the requested core index, skips work on single-core systems, and repeatedly tries to pin the current process using either `sched_setaffinity` or `thread_policy_set`, halving the target index on failure until it succeeds.

## Dependencies
Depends on generated `setcore_stubs.h`, platform headers (`sched.h`, Mach headers, `windows.h`), OCaml runtime headers, and `unistd.h`.

## Integration Points
This file provides the actual implementation behind `Setcore.numcores` and `Setcore.setcore`, which feed Parmap's core-pinning feature.

## Risks
The retry logic can degrade to repeated attempts on invalid or constrained affinity settings and prints directly to stderr. Platform coverage is conditional and behavior differs by OS and scheduler capabilities.

## Test/Build Signals
Compilation validates the configure/configurator feature probes. Runtime signals include successful pinning on supported systems and understandable stderr output on failure paths.
