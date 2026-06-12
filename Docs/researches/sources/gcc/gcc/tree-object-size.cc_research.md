# Research: sources/gcc/gcc/tree-object-size.cc

## Purpose
`tree-object-size.cc` computes and propagates values for `__builtin_object_size` and `__builtin_dynamic_object_size`. It serves both as a query engine (`compute_builtin_object_size`) and as two GIMPLE passes that simplify or partially fold object-size builtins using SSA-based pointer provenance and object-size bounds analysis.

## Important APIs/Data Structures
- `object_size_info`: per-computation state with the requested object-size mode, pass number, work bitmaps, change tracking, and loop-detection stacks.
- `object_size`: cached result pair containing remaining bytes to the end of the object and whole-object size.
- Global caches `object_sizes[OST_END]` and `computed[OST_END]`: memoized per-SSA-name results for all object-size modes from `tree-object-size.h`.
- `decl_init_size(tree, bool)`: exported helper for deriving declared object size, including flexible array member adjustments.
- `compute_builtin_object_size(tree, int, tree *)`: exported query entry point; the central analysis driver.
- `addr_object_size`, `expr_object_size`, `merge_object_sizes`, `plus_stmt_object_size`, `cond_expr_object_size`, and `call_object_size`: the core transfer functions over different SSA definitions and expressions.
- `collect_object_sizes_for`: recursive use-def traversal that computes or revisits the size of one SSA pointer.
- `check_for_plus_in_loops` and `_1`: special loop detector for minimum-size mode to collapse increasing pointer cycles to zero.
- `init_object_sizes` and `fini_object_sizes`: exported cache lifecycle hooks.
- `object_sizes_execute`: shared pass driver for late and early object-size simplification.
- `pass_object_sizes` and `pass_early_object_sizes`: pass wrappers.

## Control Flow
`compute_builtin_object_size` first handles trivial `ADDR_EXPR` queries with `addr_object_size`, then rejects unsupported non-pointer or non-SSA forms. If the global caches are not initialized and optimization is off, it falls back to a small recursive handling of `POINTER_PLUS_EXPR`; otherwise it builds an `object_size_info` and launches a multi-pass analysis.

The analysis structure is:
1. Pass 0 walks SSA use-def chains via `collect_object_sizes_for`, initializing each visited pointer with a worst-case seed and computing what can be derived immediately.
2. For dynamic object-size modes, pass 1 gimplifies non-trivial size expressions into SSA temporaries.
3. For minimum-size modes, a loop-detection pass scans reexamination candidates and forces zero for positive pointer-increment cycles.
4. Pass 2 repeatedly revisits pending SSA names until no cached size improves.

`collect_object_sizes_for` dispatches on the defining statement:
- `GIMPLE_ASSIGN`: handles pointer plus, conditional pointers, direct SSA propagation, or expression-based base cases.
- `GIMPLE_CALL`: either propagates through pass-through calls or asks call-specific logic for allocation/access semantics.
- `GIMPLE_NOP`: handles parameter default defs specially and otherwise marks unknown.
- `GIMPLE_PHI`: merges predecessor sizes or builds dynamic PHI expressions.

The pass side, `object_sizes_execute`, scans all basic blocks for builtin object-size calls. The early mode only augments type-1 and type-3 queries with `MIN_EXPR` or `MAX_EXPR` against a constant bound, preserving later optimization flexibility. The normal mode tries to fold dynamic object-size calls into expressions, falls back to ordinary object-size when needed, and then replaces builtin results with constants when possible, followed by simple DCE of dead SSA names.

## Dependencies
- Tree/GIMPLE/SSA infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-dfa.h`.
- Folding and gimplification: `fold-const.h`, `gimple-fold.h`, `gimplify-me.h`, `gimplify.h`.
- Builtin and attribute support: `builtins.h`, `attribs.h`, `stringpool.h`.
- Cleanup pass support: `tree-ssa-dce.h`.
- Pass framework and dumping: `tree-pass.h`, `gimple-pretty-print.h`.

## Integration Points
- The exported helpers in `tree-object-size.h` are used by other GCC code that wants a direct object-size query without running the simplification pass.
- The file models semantics of allocation and access-related builtins, so frontend-lowered library calls and builtin expansion choices directly affect analysis precision.
- The passes feed later optimization and diagnostics by replacing builtins with constants or simplified SSA expressions.
- Cache initialization and teardown are global to the current function's analysis context; callers must respect that lifecycle to avoid stale results across passes.

## Risks
- Precision depends heavily on correct modeling of pointer arithmetic, flexible array members, pass-through calls, and allocation builtins; a small mistake can flip a warning or optimization from safe to unsound.
- The dynamic mode stores intermediate `MODIFY_EXPR` and `TREE_VEC` placeholders before gimplification, so refactors must preserve the staged representation invariants.
- Loop handling for minimum sizes is intentionally conservative; changes here can create nontermination, excessive compile-time, or unsound nonzero minima.
- The late pass rewrites builtin calls and propagates constants into uses, so incorrect folding can cascade widely through later optimization and diagnostics.

## Test/Build Signals
- Dump output includes detailed per-pointer tracing such as "Computing ... object size", dependency-loop notices, reexamination logs, and final size summaries; these are key signals in `-fdump-tree-objsz-details`.
- Strong regression coverage should include stack objects, heap allocators, flexible array members, nested `MEM_REF`s, PHI-merged pointers, pass-through wrapper calls, dynamic object-size builtins, and loop-carried pointer increments.
- Build-time failures would likely surface as verifier issues after gimplified size-expression insertion or as incorrect folding of builtin calls to out-of-range constants.
