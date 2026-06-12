# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/feasibility-3.c

## Purpose
Reduced and adapted from Linux: fs/proc/inode.c: proc_reg_open (GPL v2.0). Types. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `pde_is_permanent`, `PROC_I`, `PDE`, `proc_reg_open`
- Named structs/types in play: `struct file`, `struct kmem_cache`, `struct proc_dir_entry`, `struct inode`, `struct proc_ops`, `struct completion`, ...
- Externally modeled APIs/calls: `__builtin_offsetof`, `int`, `open`, `kmem_cache_alloc`, `kmem_cache_free`

## Control flow
- `pde_is_permanent` (lines 65-68): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `PROC_I` (lines 70-74): primarily exercises call modeling for `__builtin_offsetof`.
- `PDE` (lines 76-79): calls local helpers `PROC_I`.
- `proc_reg_open` (lines 90-138): acquires resources via `open`; calls local helpers `PDE`, `pde_is_permanent`; uses `goto`-based cleanup; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `uninit`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-additional-options "-Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex" }`; `{ dg-require-effective-target named_sections }`
- Forbidden diagnostics: `uninit`
