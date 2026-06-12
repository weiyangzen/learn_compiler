# Research: sources/gcc/gcc/go/go-gcc.cc

## Purpose
This file is the main GCC-backed implementation of the abstract `Backend` interface used by the Go frontend. It translates frontend concepts such as types, expressions, variables, statements, functions, labels, and builtins into GCC `tree` nodes and finalized middle-end declarations.

## Important APIs/Data Structures
- Wrapper classes over `tree`: `Gcc_tree`, `Btype`, `Bexpression`, `Bstatement`, `Bfunction`, `Bblock`, `Blabel`.
- `Bvariable`, which carries both the real decl and an optional original zero-sized type so references can preserve zero-size semantics.
- Class `Gcc_backend : public Backend`, implementing large method families for:
  - Type construction and placeholders.
  - Constant and computed expression building.
  - Statement, block, and control-flow generation.
  - Global/local/temporary/implicit/immutable variable creation.
  - Function and label creation.
  - Builtin lookup/definition and final emission.
- Internal builtins registry `std::map<std::string, Bfunction*> builtin_functions_`.

## Control Flow
Construction of `Gcc_backend` seeds builtin functions needed by the frontend, including atomic fetch-add helpers, `__builtin_expect`, memory operations, and bit-counting helpers. During compilation, frontend calls build up trees through the `Backend` virtual surface. Methods create or transform GCC nodes, preserve long-lived trees from GC, and attach attributes or debug/source locations. Final emission occurs in `write_global_definitions`, which gathers non-error declarations, ensures functions have `struct function` state, finalizes them with `cgraph_node::finalize_function`, and passes the whole definition set to `wrapup_global_declarations`. `write_export_data` delegates package metadata emission to `go_write_export_data`.

## Dependencies
The file depends deeply on GCC internals: `tree`, fold/build helpers, storage layout, call and gimplify support, callgraph finalization, builtin registration, function structures, output helpers, GMP/MPFR/MPC-backed constants, and Go frontend abstractions from `gogo.h` and `backend.h`.

## Integration Points
`go_get_backend()` exports this implementation through `go-gcc.h`, and `go-lang.cc` instantiates it during frontend initialization. The code also integrates with `go-c.h` helpers such as `go_preserve_from_gc` and `go_write_export_data`, and includes `gimplify.h` because generated trees must satisfy later GIMPLE lowering.

## Risks
This file is large and tightly coupled to GCC tree invariants. Subtle bugs in type construction, zero-sized object handling, static chains, attribute attachment, or finalization can produce malformed IR or backend crashes far downstream. Its scope also means API drift in either GCC internals or the frontend `Backend` abstraction will break many methods at once.

## Test/Build Signals
Build coverage is broad because almost every gccgo compilation goes through this file. Useful signals include frontend unit/integration tests that exercise type lowering, control flow, zero-sized globals, builtins, exception/defer handling, and final code generation through GIMPLE and RTL passes.
