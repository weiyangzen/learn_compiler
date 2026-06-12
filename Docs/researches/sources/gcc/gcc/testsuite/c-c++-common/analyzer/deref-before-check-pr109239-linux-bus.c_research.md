# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr109239-linux-bus.c

## Purpose
Reduced from linux-5.10.162's drivers-base-bus.c. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `sysfs_remove_file_ns`, `sysfs_remove_file`, `to_kset`, `kset_get`, `kset_put`, `bus_get`, `bus_put`, `bus_remove_file`, ...
- Named structs/types in play: `struct list_head`, `struct kobject`, `struct attribute`, `struct kset`, `struct bus_type`, `struct device`, ...
- Externally modeled APIs/calls: `__builtin_offsetof`, `kobject_get`, `kobject_put`, `device_unregister`

## Control flow
- `sysfs_remove_file_ns` (lines 27-33): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `sysfs_remove_file` (lines 35-40): calls local helpers `sysfs_remove_file_ns`.
- `to_kset` (lines 56-64): primarily exercises call modeling for `__builtin_offsetof`.
- `kset_get` (lines 66-71): calls local helpers `to_kset`.
- `kset_put` (lines 73-78): primarily exercises call modeling for `kobject_put`.
- `bus_get` (lines 104-112): calls local helpers `kset_get`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'bus' for NULL after already dereferencing it`.
- `bus_put` (lines 114-119): calls local helpers `kset_put`; has conditional branches that split analyzer state.
- `bus_remove_file` (lines 121-128): calls local helpers `bus_get`, `sysfs_remove_file`, `bus_put`; has conditional branches that split analyzer state.
- `remove_probe_files` (lines 138-143): calls local helpers `bus_remove_file`.
- `bus_unregister` (lines 145-154): calls local helpers `remove_probe_files`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `pointer 'bus' is dereferenced here`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-delete-null-pointer-checks -O2" }`
- Forbidden diagnostics: `check of 'bus' for NULL after already dereferencing it`, `pointer 'bus' is dereferenced here`
