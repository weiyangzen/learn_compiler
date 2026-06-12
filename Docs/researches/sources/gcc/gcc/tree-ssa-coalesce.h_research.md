# Research: sources/gcc/gcc/tree-ssa-coalesce.h

## Purpose
This header is the narrow public interface for the SSA coalescing implementation in `tree-ssa-coalesce.cc`. It exposes only the pass entry point and the legality predicate needed by other SSA and out-of-SSA components.

## Important APIs and data structures
- `coalesce_ssa_name (var_map)`: runs the full coalescing pipeline on the partitions described by the supplied `var_map`.
- `gimple_can_coalesce_p (tree, tree)`: answers whether two SSA names are legally coalescible under current optimization and type/layout constraints.
- The header itself introduces no new structures; it relies on opaque types such as `var_map`, `tree`, and the GCC SSA/GIMPLE type system already visible to includers.

## Control flow
There is no executable logic in the header. Control flow is entirely indirect: callers include this header, build or obtain a `var_map`, and invoke `coalesce_ssa_name`; code that wants a cheap legality check before queuing pairs or asserting partition invariants can call `gimple_can_coalesce_p`.

## Dependencies
- Relies on prior inclusion of declarations for `var_map` and `tree`.
- Protected by `GCC_TREE_SSA_COALESCE_H`.
- Coupled directly to the implementation in `tree-ssa-coalesce.cc`, which supplies both exported symbols.

## Integration points
- Out-of-SSA and related SSA-lowering code use this header to invoke the coalescer.
- Any code that needs to stay consistent with the coalescer's type/register/promotion rules can use `gimple_can_coalesce_p` instead of duplicating that logic.
- Because the interface is minimal, it keeps implementation details like pair tables and conflict graphs private to the `.cc` file.

## Risks
- The header is thin, so the main risk is semantic drift: callers may assume weaker or stronger guarantees from `gimple_can_coalesce_p` than the implementation actually provides.
- Because `var_map` is opaque here, misuse is only caught at compile time elsewhere or by runtime assertions in the implementation.
- Any change to the exported function signatures has wide impact because this header is the single declared contract.

## Test/build signals
- The primary build signal is whether units including this header still compile after interface changes.
- There are no local tests or assertions in the header; validation depends on consumers successfully linking against `tree-ssa-coalesce.cc` and on pass-level regression coverage.
