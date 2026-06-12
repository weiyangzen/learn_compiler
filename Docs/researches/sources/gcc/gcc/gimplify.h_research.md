# Research: sources/gcc/gcc/gimplify.h

## Purpose
This header declares the public interface to GCC's gimplification phase: the step that lowers generic `tree` expressions and statements into forms acceptable to GIMPLE. In this subset it is the contract consumed by language frontends, including the Go frontend in `sources/gcc/gcc/go/go-lang.cc` and `sources/gcc/gcc/go/go-gcc.cc`.

## Important APIs/Data Structures
- `gimple_predicate`: callback type used to validate whether a `tree` is acceptable in a given lowered position.
- `enum fallback` / `fallback_t`: policy flags controlling whether gimplification may synthesize temporaries and whether failure is tolerated.
- `enum gimplify_status`: result protocol for gimplifiers (`GS_ERROR`, `GS_UNHANDLED`, `GS_OK`, `GS_ALL_DONE`).
- Core entry points: `gimplify_expr`, `gimplify_stmt`, `gimplify_body`, `gimplify_arg`, `gimplify_assign`, `gimplify_self_mod_expr`, `gimplify_va_arg_expr`.
- Context helpers: `push_gimplify_context`, `pop_gimplify_context`, `free_gimplify_stack`, `gimple_current_bind_expr`, `gimple_bind_expr_stack`.

## Control Flow
The file itself contains no executable logic; it defines the lowering protocol. Callers push a gimplify context, invoke expression/statement lowering routines, accumulate generated code in `gimple_seq` pre/post lists, then pop the context once a body or statement region is complete. Status codes let frontend hooks either finish lowering, delegate back to generic code, or surface errors.

## Dependencies
The declarations assume GCC middle-end types such as `tree`, `gimple`, `gimple_seq`, `gbind`, `vec<gbind *>`, `location_t`, `gomp_target`, and `function`. The API also exposes OpenMP-specific helpers such as `omp_firstprivatize_variable` and iterator-loop context management.

## Integration Points
`go-lang.cc` uses `gimplify_expr` from its `go_langhook_gimplify_expr` hook to pre-gimplify a Go call's static chain because the generic gimplifier does not handle that operand correctly. `go-gcc.cc` includes this header while constructing IR that must ultimately satisfy GIMPLE invariants.

## Risks
The contract is stateful: incorrect use of context push/pop or wrong fallback flags can create malformed GIMPLE, leaked temporaries, or delayed diagnostics. The comment explicitly warns that `gimple_predicate` checks only top-level form, so callers cannot assume recursive validity.

## Test/Build Signals
Build-time signals are strong: many interfaces are typed on GCC internals and will fail to compile if surrounding IR types change. Runtime correctness is usually validated later by GIMPLE verification and by frontend hooks that return `GS_UNHANDLED` or `GS_ERROR` consistently.
