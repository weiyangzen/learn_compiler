# Research: sources/gcc/gcc/rust/backend/rust-constexpr.cc

## Purpose
This file implements compile-time constant evaluation support for the GCC Rust frontend/backend bridge. It is a large Rust-namespaced port of GCC C++ `constexpr` machinery, providing expression folding, constant-expression validation, constexpr function definition capture, constexpr call memoization, and interpreter-style evaluation over GCC `tree` IR. The main externally visible role is to reduce Rust expressions to constant `tree` values via `fold_expr`, while also supporting storage and later replay of constexpr-capable function bodies through `maybe_save_constexpr_fundef`.

## Important APIs and Data Structures
- `fold_expr(tree expr)`: primary entry point in this file. It constructs a `constexpr_global_ctx` and `constexpr_ctx`, evaluates `expr` through `eval_constant_expression`, and returns the folded `tree`.
- `maybe_save_constexpr_fundef(tree fun)`: snapshots a function body with `copy_fn` and registers it in the constexpr function table for later constant evaluation.
- `is_instantiation_of_constexpr(tree fun)`, `literal_type_p(tree t)`, `is_valid_constexpr_fn(tree fun, bool complain)`, `potential_constant_expression(tree t)`, `is_constant_expression(tree t)`, `is_static_init_expression(tree t)`, `maybe_constant_value(tree t, tree decl, bool manifestly_const_eval)`, `fold_non_dependent_init(...)`: helper and classification APIs that other GCC/Rust code can use to ask whether an expression or function fits constexpr rules and to request folding.
- `constexpr_global_ctx`: global mutable evaluation state for a single outer constant-evaluation run. It stores local/temporary values in `hash_map<tree, tree> values`, operation counts, heap-tracking vectors, cleanups, modifiable-variable restrictions, and heap deallocation counts.
- `constexpr_ctx`: per-recursive-call evaluation frame. It carries the `global` context, current `rust_constexpr_call`, loop-local `save_exprs`, aggregate-construction state (`ctor`, `object`), switch-tracking state, parent aggregate context, and policy flags (`quiet`, `strict`, `manifestly_const_eval`).
- `rust_constexpr_fundef`: saved constexpr function definition record with `decl`, copied `body`, copied `parms`, and copied `result`.
- `rust_constexpr_call`: memoization key/value for constexpr invocation results, including `fundef`, argument `bindings`, final `result`, cached `hash`, and `manifestly_const_eval`.
- Global tables: `constexpr_fundef_table` caches saved function definitions; `constexpr_call_table` caches evaluated calls; `fundef_copies_table` manages reusable unshared copies of function bodies; `cv_cache` caches folded constant values.
- Utility helpers such as `verify_constant`, `reduced_constant_expression_p`, `find_array_ctor_elt`, `unshare_constructor`, `fold_pointer_plus_expression`, and `maybe_fold_addr_pointer_plus` implement low-level tree normalization and safety checking.

## Control Flow
- The high-level evaluation path starts at `fold_expr`, which seeds cleanups and flags, then delegates to `eval_constant_expression`.
- `eval_constant_expression` is the central dispatcher over `TREE_CODE`. It recursively evaluates literals, declarations, conversions, array accesses, conditionals, loops, switches, calls, stores, constructors, unary/binary/ternary expressions, and statement lists. It threads `non_constant_p`, `overflow_p`, and `jump_target` to model failure, UB-like overflow, and control-flow transfers.
- Calls are routed through `eval_call_expression`, which can reuse `constexpr_call_table`, build/reuse copied function bodies from `fundef_copies_table`, bind arguments, and interpret saved bodies under a nested `constexpr_ctx`.
- Function definitions enter the system through `maybe_save_constexpr_fundef`, which copies the current function into a `rust_constexpr_fundef` and inserts it into `constexpr_fundef_table`.
- Potentiality checks use `potential_constant_expression_1`, a non-evaluating structural walk that decides whether an expression could be constexpr-valid. It has dedicated handling for short-circuit boolean operators, loops, switches, volatile reads, forbidden constructs, and non-constexpr calls.
- Outer folding and cache integration are handled by `cxx_eval_outermost_constant_expr`, `maybe_constant_init_1`, and `maybe_constant_value`, which decide when to evaluate, when to reuse cached results, and when to preserve non-constant forms.
- Aggregate and memory-like operations use helpers such as `find_array_ctor_elt`, `eval_and_check_array_index`, `extract_string_elt`, `fold_indirect_ref_1`, and constructor unsharing logic to emulate object/subobject access inside the tree interpreter.

## Dependencies
- Local Rust-side headers: `rust-constexpr.h`, `rust-location.h`, `rust-diagnostics.h`, `rust-tree.h`.
- GCC middle-end/front-end facilities: `tree.h` via header inclusion, plus `fold-const.h`, `realmpfr.h`, `convert.h`, `print-tree.h`, `gimplify.h`, `tree-iterator.h`, `timevar.h`, `varasm.h`, `cgraph.h`, `tree-inline.h`, `vec.h`, `function.h`, `diagnostic.h`, `target.h`, and `builtins.h`.
- Generated GC integration: `#include "gt-rust-rust-constexpr.h"` at the end indicates GTY/ggc participation for the saved tables and nodes.
- It relies heavily on GCC `tree` APIs/macros and generic helpers such as `copy_fn`, `build*_loc`, `fold_*`, `rs_walk_tree`, `rs_tree_equal`, `tsi_range`, `DECL_*`, `TREE_*`, `TYPE_*`, and diagnostic emitters.

## Integration Points
- The header exposes `fold_expr` and `maybe_save_constexpr_fundef`; this `.cc` file provides their definitions and most of the constexpr subsystem used by Rust constant evaluation.
- Frontend code that marks a function constexpr-capable is expected to call `maybe_save_constexpr_fundef` after the function body exists, so later constant folding can retrieve and interpret it.
- Any Rust lowering/building stage that needs a constant `tree` can call `fold_expr` or the broader classification/folding helpers in this file.
- Diagnostics produced here use Rust-specific wrappers like `rust_error_at` in some places and GCC generic diagnostics in many others, so it sits at the boundary between Rust frontend semantics and GCC core constant-evaluation infrastructure.
- The call/value caches imply repeated constant-evaluation requests across a translation unit share memoized results and saved function bodies.

## Risks
- The file is explicitly a port/fork of GCC C++ constexpr code, and several sections remain incomplete or intentionally stubbed. `fold_expr` contains a `// more logic here to possibly port` comment, and `maybe_save_constexpr_fundef` begins with `// FIXME`, indicating the outermost-evaluation and function-capture flow is not fully aligned with upstream behavior.
- `is_valid_constexpr_fn` only validates parameter literal-typeness and does not validate return type or body semantics. `explain_invalid_constexpr_fn` is mostly commented out, so diagnostics and enforcement are partial.
- The implementation still uses many C++-named routines (`cxx_eval_outermost_constant_expr`, comments about templates, `std::allocator`, `construct_at`, dynamic cast, etc.), which suggests semantic mismatches or dead branches for Rust may remain.
- Because this is a large interpreter over GCC `tree` nodes, unsupported `TREE_CODE`s fall into `sorry (...)`/`rust_unreachable()`. New Rust lowering patterns could break constant evaluation if they emit forms not covered here.
- Memoization and body-copy logic are sensitive to `DECL_UID` generation and GC interactions. The `uid_sensitive_constexpr_evaluation_*` machinery exists specifically to avoid cache corruption or UID instability, which is a fragile integration area.
- Diagnostics mix generic GCC wording and Rust-specific wording; user-facing errors may be inconsistent or misleading for Rust source constructs.

## Test/Build Signals
- There are no tests or build commands in this file itself, but several signals indicate it is compiled as part of GCC Rust support: namespace `Rust::Compile`, GTY annotations, and the generated `gt-rust-rust-constexpr.h` include.
- Internal assertions such as `rust_assert`, `gcc_assert`, `gcc_checking_assert`, and `rust_unreachable` serve as debug-time validation points during compiler builds.
- Comments like `forked from gcc/cp/constexpr.cc` and `ported from cxx_eval_outermost_constant_expr` show intended parity with GCC C++ constexpr behavior; regression risk is best assessed by Rust constant-evaluation tests plus compiler self-builds that exercise const items, array bounds, constexpr-like function folding, and diagnostics.
