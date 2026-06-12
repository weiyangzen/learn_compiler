# Research: sources/gcc/gcc/tree-ssa-scopedtables.cc

## Purpose
This implementation file provides the concrete behavior behind the scoped expression and const/copy tables declared in `tree-ssa-scopedtables.h`. It gives SSA dominator optimizations a way to hash and compare normalized expressions, record scope-local available expressions and condition truths, derive a few extra simplifications from known relationships, and unwind all of that state as dominance traversal exits a scope.

## Important APIs/Data Structures
- Core stack operations:
  - `avail_exprs_stack::pop_to_marker`
  - `avail_exprs_stack::record_expr`
  - `avail_exprs_stack::lookup_avail_expr`
  - `avail_exprs_stack::record_cond`
  - `const_and_copies::pop_to_marker`
  - `const_and_copies::record_const_or_copy_raw`
  - `const_and_copies::record_const_or_copy`
- Expression canonicalization and comparison:
  - `avail_expr_hash`
  - `hashable_expr_equal_p`
  - `equal_mem_array_ref_p`
  - `expr_elt_hasher::equal`
  - `inchash::add_expr_commutative`
  - `inchash::add_hashable_expr`
- `expr_hash_elt` lifecycle and diagnostics:
  - constructors from `gimple *`, `hashable_expr *`, and copy constructor
  - destructor handling variable-size call/PHI argument arrays
  - `print(FILE *)`
- Condition recording helpers:
  - `initialize_expr_from_cond`
  - internal `build_and_record_new_cond`
  - `record_conditions`
- Alias-sensitive helper:
  - `vuse_eq`, used during memory-expression reuse checks.

## Control Flow
1. `lookup_avail_expr` builds an `expr_hash_elt` from the current GIMPLE statement and determines its candidate result tree.
2. It ignores pure copies and constant assignments because those are handled through `SSA_NAME_VALUE` rather than the expression table.
3. The expression hash table is queried with optional insertion. On a miss, a fresh `expr_hash_elt` is installed, pushed onto the unwind stack, and optionally simplified through `simplify_binary_operation`.
4. On a hit for memory expressions, the implementation compares virtual uses; if the VUSEs differ, it performs a bounded alias-walk (`walk_non_aliased_vuses`) to prove the dominating memory state is still reusable. Failing that, an inserting lookup can replace the entry while recording the previous one for restoration.
5. When a reusable entry is found, its LHS is valueized through `SSA_NAME_VALUE` before being returned to the caller.
6. `record_cond` stores known boolean facts in the same table, allowing later expression lookups to reuse branch-derived knowledge.
7. `record_conditions` expands a proven comparison into additional implied comparisons, especially for ordered/unordered floating-point relations, then pushes both the true condition and the false inverted condition descriptors.
8. On scope exit, `pop_to_marker` for each stack walks backward until the marker, deleting, restoring, or resetting hash/SSA-value state as needed.

## Dependencies
- Core GCC IR and pass infrastructure from the included headers:
  - `function.h`
  - `basic-block.h`
  - `tree.h`
  - `gimple.h`
  - `tree-pass.h`
- Tree comparison, hashing, and folding support:
  - `fold-const.h`
  - `stor-layout.h`
  - `internal-fn.h`
- SSA/memory analysis helpers:
  - `tree-dfa.h`
  - `tree-eh.h`
  - `tree-ssa-threadedge.h`
  - alias walks through `walk_non_aliased_vuses`
- Diagnostic channels:
  - `dump_file`
  - `dump_flags`
  - `TDF_DETAILS`
  - pretty-printers for trees and GIMPLE concepts

## Integration Points
- This file is the executable half of `tree-ssa-scopedtables.h`; dominance-based optimizers rely on it for expression redundancy discovery and scoped rollback.
- It integrates tightly with GCC's `SSA_NAME_VALUE` propagation by treating copy/constant facts separately from structural expression hashing.
- Memory-expression reuse is coupled to alias analysis and virtual operand chains, so the table participates directly in load/store optimization legality.
- `record_conditions` turns branch-threading or edge facts into hash-table entries, linking this code to condition propagation and jump-threading style passes.
- Dump support is pervasive, indicating the implementation is expected to be inspected through optimization dumps during compiler debugging.

## Risks
- Correctness depends on hash/equality staying aligned with GCC's semantic equality rules; divergence can cause silent misoptimization rather than obvious crashes.
- `simplify_binary_operation` encodes targeted algebraic implications from equality or ordering facts. That is profitable, but each case is delicate, especially for floating-point NaN and fixed-point corner cases.
- The alias-walk path is intentionally bounded by `param_sccvn_max_alias_queries_per_access`, so precision is heuristic and may vary with tuning.
- `equal_mem_array_ref_p` only normalizes common fixed-size references; equivalent variable-sized accesses fall back to less specialized matching and could miss optimization opportunities.
- Stack unwinding restores previous hash entries and `SSA_NAME_VALUE` state manually; bugs here would leak facts across scopes and be difficult to localize.

## Test/Build Signals
- Detailed dump logging (`LKUP`, `FIND`, `COPY`, unwind traces) is a strong signal that this code is validated through GCC tree dump comparisons in regression tests.
- The implementation touches aliasing, EH landing-pad equivalence for pure calls, floating-point comparison implications, and PHI/call heap ownership, so bootstrap and tree-SSA regression suites are likely the main safety net.
- Parameters such as `param_sccvn_max_alias_queries_per_access` show that some behavior is configuration-sensitive and should be exercised under optimization-focused test coverage.
- Because this file underpins dominance-based expression reuse, failures would likely surface as widespread optimizer regressions rather than isolated functionality breaks.
