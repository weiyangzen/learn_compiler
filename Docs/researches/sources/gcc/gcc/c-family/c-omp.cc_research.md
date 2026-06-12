# Research: sources/gcc/gcc/c-family/c-omp.cc

## Purpose

This file constructs and validates OpenACC/OpenMP parse trees for the C-family front ends. It turns parsed pragmas and clauses into GCC `tree` nodes, lowers some directives directly into builtin calls, validates loop and clause semantics, normalizes mapping and clause distributions for combined constructs, and classifies directive spellings.

## Important APIs/data structures

- Directive completion/building entry points:
  - `c_finish_oacc_wait`
  - `c_finish_omp_master`
  - `c_finish_omp_masked`
  - `c_finish_omp_taskgroup`
  - `c_finish_omp_critical`
  - `c_finish_omp_ordered`
  - `c_finish_omp_barrier`
  - `c_finish_omp_taskwait`
  - `c_finish_omp_taskyield`
  - `c_finish_omp_atomic`
  - `c_finish_omp_depobj`
  - `c_finish_omp_flush`
  - `c_finish_omp_for`
- Loop-validation helpers:
  - `check_omp_for_incr_expr`
  - `c_omp_for_incr_canonicalize_ptr`
  - `c_omp_check_loop_iv`
  - `c_omp_check_loop_iv_exprs`
  - `c_omp_check_loop_binding_exprs`
  - `c_omp_find_generated_loop`
- Clause-management and mapping helpers:
  - `c_omp_split_clauses`
  - `c_omp_adjust_map_clauses`
  - `c_omp_instantiate_mappers`
  - `c_omp_address_inspector` methods such as `check_clause`, `get_root_term`, `map_supported_p`, `expand_map_clause`
- Directive metadata:
  - `const struct c_omp_directive c_omp_directives[]`
  - `c_omp_categorize_directive(...)`
- Internal data structures:
  - `struct c_omp_check_loop_iv_data` for tree-walk validation state
  - `struct map_clause` for merging map-clause facts on target constructs

## Control flow

The file spans several layers of OpenMP/OpenACC handling.

Simple directive finishers either construct dedicated `OMP_*` tree nodes (`master`, `masked`, `taskgroup`, `critical`, `ordered`) or emit direct builtin calls (`barrier`, `taskwait`, `taskyield`, `flush`, `oacc wait`). They attach locations and clauses, then insert the result into the current statement list with `add_stmt`.

More complex constructs perform semantic normalization before tree creation:

- `c_finish_omp_atomic` validates operand types, rejects `_Atomic` objects in inappropriate positions, handles read/update/capture/compare forms, builds the correct `OMP_ATOMIC*` node shape, and records memory-order / weak semantics.
- `c_finish_omp_for` validates each collapsed-loop iterator, rewrites declaration-style initializers into assignments, canonicalizes comparison/increment forms, handles pointer iteration increments, and finally packages the loop nest into an `OMP_FOR`/related node.

The loop-validation subsystem then walks expressions to catch illegal references to loop iterators. `c_omp_check_loop_iv_r` diagnoses references in initializer/condition/increment expressions; `c_omp_check_nonrect_loop_iv` recognizes allowed non-rectangular dependence forms and rewrites them into canonical `TREE_VEC` form; `c_omp_check_loop_binding_exprs` separately checks for variables that are bound inside loop bodies but referenced by loop-control expressions outside the valid region.

Clause processing is another major phase. `c_omp_split_clauses` distributes clause lists across the implicit nested constructs that make up combined directives, sometimes duplicating or retagging clauses so later finishers and gimplification see the right ownership. Mapping support then adjusts target data clauses: `c_omp_adjust_map_clauses` marks pointer cases addressable when attach/detach semantics are required, while `c_omp_address_inspector` analyzes component/array/reference accesses and can expand implicit attach/detach map chains. Mapper instantiation logic rewrites user-defined mapper uses into clause lists suitable for later lowering.

At the lexical/directive-identification edge, `c_omp_directives[]` enumerates supported directive spellings and categories, and `c_omp_categorize_directive` resolves one-, two-, and three-word directive names for parser consumption. Variant/metadirective expansion is handled by `c_omp_expand_variant_construct`, which recursively builds nested conditional statement trees from candidate variants.

## Dependencies

- Core C-family frontend support from `c-common.h` and `c-pragma.h`.
- OpenMP/OpenACC metadata from `omp-general.h`, `gomp-constants.h`, and `memmodel.h`.
- GCC tree construction/manipulation infrastructure: `tree`, `tree-iterator.h`, `gimple-expr.h`, `gimplify.h`, `attribs.h`, `langhooks.h`, `bitmap.h`.
- Builtin declarations such as `BUILT_IN_GOMP_*`, `BUILT_IN_SYNC_SYNCHRONIZE`, `BUILT_IN_ATOMIC_THREAD_FENCE`, `BUILT_IN_GOACC_WAIT`.
- Extensive use of `OMP_*` node and clause accessors/macros provided elsewhere in GCC.

## Integration points

- Called from C and C++ parsers after pragma parsing to build frontend AST nodes for OpenMP/OpenACC.
- Feeds later generic lowering/gimplification passes by canonicalizing loops, atomics, and mapping clauses into the shapes those passes expect.
- Uses target/runtime-facing builtin decls to represent standalone synchronization constructs directly.
- Couples tightly to pragma parsing tables and clause masks; parser and semantic code must agree on directive categorization and split behavior.
- Interacts with attribute handling (`omp declare target`), user-defined mappers, and metadirective variant selection, so it spans both statement and declarative OpenMP features.

## Risks

- This is a large semantic choke point with many spec-dependent corner cases. Regressions can appear as parser acceptance bugs, wrong AST shapes, incorrect gimplification inputs, or silent runtime miscompilation.
- Loop handling is particularly fragile: iterator canonicalization, non-rectangular nest recognition, generated-loop traversal, and body-binding checks all rely on subtle tree shapes.
- Clause splitting duplicates and retargets clauses across combined constructs. Any mismatch here can produce double-application, lost semantics, or downstream invariants failing.
- Mapping logic is pointer- and alias-sensitive. Attach/detach expansion, declare-target interactions, and mapper instantiation can easily drift from runtime expectations.
- The directive table must remain sorted and synchronized with parser assumptions; otherwise lookup or categorization can fail in non-obvious ways.

## Test/build signals

- No file-local selftests are present despite the file's size.
- Build success is necessary but weak; meaningful validation depends on GCC OpenMP/OpenACC tests covering directive parsing, clause legality, atomics, loop collapse/non-rectangular nests, mapper expansion, target mappings, and metadirectives.
- The presence of many `error_at`, `sorry_at`, and `gcc_assert` sites indicates that regression tests should watch both accepted/rejected source patterns and internal invariant stability under checking builds.
