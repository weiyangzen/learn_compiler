# Research: sources/gcc/gcc/fortran/iresolve.cc

## Purpose

`iresolve.cc` resolves GNU Fortran intrinsic procedures after argument matching. It assigns result types, shapes, character lengths, coercions, and backend/runtime symbol names for intrinsic functions and subroutines. In practice, it is the bridge between a generic intrinsic call in the AST and a concrete implementation choice such as `__acos_r8`, `random_seed_i4`, or `atomic_define`.

## Important APIs and Data Structures

- `gfc_get_string(const char *format, ...)`: interns generated symbol names through GCC's identifier table, giving stable storage for resolver-generated library entry names.
- Core helper routines:
  - `check_charlen_present`
  - `resolve_mask_arg`
  - `resolve_bound`
  - `resolve_transformational`
  - `generate_reduce_op_wrapper`
  - `create_formal_for_intents`
- Resolution entry points follow the pattern `gfc_resolve_*` and operate either on:
  - `gfc_expr *f` for intrinsic functions
  - `gfc_code *c` for intrinsic subroutines
- Important frontend data manipulated here:
  - `gfc_expr`
  - `gfc_typespec`
  - `gfc_actual_arglist`
  - `gfc_intrinsic_sym`
  - `gfc_formal_arglist`
  - `gfc_namespace`
  - `gfc_symtree`
- Representative behaviors:
  - result-type synthesis (`gfc_resolve_abs`, `gfc_resolve_realpart`)
  - argument coercion (`gfc_resolve_and`, `gfc_resolve_count`, `gfc_resolve_signal_sub`)
  - rank/shape derivation (`gfc_resolve_maxloc`, `gfc_resolve_findloc`, `gfc_resolve_transfer`)
  - library routine naming via `PREFIX(...)` and kind/type encoding

## Control Flow

The file is organized as a large catalog of intrinsic-specific resolution functions, but the repeated execution pattern is consistent:

- Read types, kinds, rank, shape, and attributes from the already matched intrinsic call.
- Normalize arguments when library implementations require specific kinds or layouts.
- Compute the intrinsic result's `gfc_typespec`, rank, corank, shape, and character-length metadata.
- Choose a concrete implementation symbol name using encoded conventions such as type letter and ABI kind.
- For subroutines, fetch a resolved symbol with `gfc_get_intrinsic_sub_symbol` and attach it to `c->resolved_sym`.

Several helpers capture common control flow:

- `resolve_bound` handles `LBOUND`/`UBOUND`-style intrinsics, including coarray-aware variants.
- `resolve_transformational` handles array transformational intrinsics, optional mask handling, dim elimination, and shared naming patterns.
- `resolve_mask_arg` forces logical arguments into library-supported kinds depending on scalar versus array usage.
- `generate_reduce_op_wrapper` synthesizes an artificial wrapper subroutine in a containing namespace so `CO_REDUCE`-style library calls can invoke user procedures through a predictable ABI.

The file also contains explicit special cases where frontend semantics and library availability diverge, such as:

- using integer library entry points for unsigned variants
- promoting `MINLOC`/`MAXLOC` result kinds to a minimum supported runtime kind and converting back afterward
- creating dummy formal arguments for elemental subroutines like `MVBITS` so later temporary-generation logic knows argument intents

## Dependencies

- Included headers show the dependency surface:
  - `tree.h` and `stringpool.h` for GCC identifier internment
  - `gfortran.h` for AST/types/global frontend state
  - `intrinsic.h` for intrinsic metadata
  - `constructor.h` for constructor traversal
  - `arith.h` for numeric/type helpers
  - `trans.h` for lowering-facing interfaces
- Heavy use of frontend helpers such as:
  - `gfc_convert_type`, `gfc_convert_type_warn`
  - `gfc_get_int_expr`, `gfc_get_shape`, `gfc_copy_shape`
  - `gfc_resolve_dim_arg`, `gfc_resolve_expr`
  - `gfc_find_symbol`, `gfc_find_derived_vtab`
  - `gfc_get_intrinsic_sub_symbol`
- Many symbol names encode libgfortran entry-point conventions, so this file implicitly depends on runtime routine availability matching those conventions.

## Integration Points

- This file is a central semantic handoff point between intrinsic matching and code generation. Once a resolver runs, the AST carries both finalized type information and the exact library/backend routine name to call.
- It integrates language-level standards evolution into runtime selection: examples include coarray/team intrinsics, unsigned support, `f_c_string`, and newer logical/real kind facilities.
- Generated names are a stable contract with runtime/library implementations. The resolver naming scheme is therefore part of the de facto ABI between the frontend and libgfortran lowering support.
- Wrapper generation for reduce-like operations integrates semantic resolution with namespace synthesis, not just name assignment.

## Risks

- The file is large and pattern-heavy, which makes copy/paste divergence a realistic maintenance risk. Many intrinsics differ by a small naming or coercion rule.
- Library naming conventions are hard-coded strings. Renaming or adding runtime entry points requires synchronized frontend updates.
- Some logic encodes fallback behavior for unsupported or partially supported kinds, especially around `MINLOC`/`MAXLOC`, `TRANSFER`, unsigned handling, and special character-length propagation. Those areas are easy to regress.
- Intrinsic resolution affects both semantic correctness and ABI selection, so mistakes can compile cleanly but call the wrong runtime entry.
- Generated wrapper subroutines and dummy formal argument lists create hidden compiler-generated symbols; bugs there can surface far from the original intrinsic call site.

## Test and Build Signals

- The dense set of `gfc_resolve_*` entry points implies broad testsuite coverage across intrinsic families, especially for type/kind combinations and shape-sensitive intrinsics.
- Explicit coercions and result-kind rewrites indicate the need for regression tests that inspect both semantics and runtime behavior, not just parse success.
- Wrapper-generation logic for reduction and subroutine resolution for intrinsics like `MVBITS`, `SYSTEM_CLOCK`, `EXECUTE_COMMAND_LINE`, and coarray features are clear candidates for integration tests.
- The use of `gfc_internal_error` in helper code shows that some invariants are expected to be enforced earlier; failing those would usually be caught by compiler self-tests or user bug reports rather than graceful diagnostics.
- I did not run a local build or tests for this report.
