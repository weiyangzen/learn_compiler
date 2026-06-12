# Research: sources/gcc/gcc/fortran/dependency.cc

## Purpose

`dependency.cc` implements the GNU Fortran front end's expression and array-reference dependency analysis. Its answers are used to decide whether assignments, `WHERE`/`FORALL`, elemental calls, pointer/target aliasing, array temporaries, and scalarizer loop direction choices are safe. The file is intentionally conservative: when it cannot prove disjointness or equality, it generally reports possible overlap so later translation can preserve Fortran semantics.

## Important APIs and Data Structures

- `enum gfc_dependency` is the local dependency lattice: `GFC_DEP_ERROR`, `GFC_DEP_EQUAL`, `GFC_DEP_FORWARD`, `GFC_DEP_BACKWARD`, `GFC_DEP_OVERLAP`, and `GFC_DEP_NODEP`. The numeric order is used as a priority order when combining per-dimension results.
- `enum range { LHS, RHS, MID }` is defined locally but is not part of the exported interface in this file.
- `gfc_expr_is_one` tests whether an expression is the integer constant one, returning a caller-provided default when the expression cannot be decided.
- `gfc_discard_nops` strips parentheses, unary plus, and widening integer conversions so comparisons see through syntactic no-ops.
- `gfc_dep_compare_expr` compares two `gfc_expr` trees. It returns `1`, `0`, `-1`, `-2`, or `-3` for greater than, equal, less than, indeterminate relation, or known unequal with unknown ordering.
- `gfc_dep_difference` computes integer expression differences for constants and simple `X +/- constant` forms, returning an initialized `mpz_t` on success.
- `gfc_check_dependency` is the broad expression-level dependency query for one assignable variable expression against another expression.
- `gfc_dep_resolver` is the main array/reference overlap resolver for two `gfc_ref` chains, optionally updating `gfc_reverse` loop-direction state.
- `gfc_check_fncall_dependency` checks whether a function or subroutine actual-argument list can interfere with a variable argument of a given `sym_intent`.
- `gfc_full_array_ref_p`, `gfc_ref_needs_temporary_p`, and `gfc_get_noncopying_intrinsic_argument` answer temporary and whole-array questions for array syntax lowering.
- `gfc_omp_expr_prefix_same` is a stricter OpenMP-oriented prefix equality check for target/map-like references.
- `gfc_are_equivalenced_arrays` detects storage aliasing through Fortran `EQUIVALENCE` groups.
- `gfc_contains_implied_index_p` and the local `contains_forall_index_p` scan expression trees for implied-do and `FORALL` indices.
- `gfc_function_dependency` detects old-style function-result dependencies in symbol bounds and character lengths.

The central data structures are the Fortran front-end AST types declared elsewhere: `gfc_expr`, `gfc_ref`, `gfc_array_ref`, `gfc_actual_arglist`, `gfc_constructor`, `gfc_symbol`, `symbol_attribute`, `gfc_array_spec`, `gfc_equiv_list`, and `gfc_equiv_info`.

## Control Flow

Expression comparison starts by normalizing expressions through `gfc_discard_nops`. `gfc_dep_compare_expr` then handles algebraic special cases before falling into type-specific comparison: constants, variables, intrinsic operators, and pure function calls. It recognizes simple integer offsets, commutative addition/multiplication cases, string concatenation equality caveats, function-call equality for pure functions with equal arguments, and conservative fallbacks for unknown or unsafe comparisons.

Array overlap is handled in layers. `gfc_dep_resolver` walks matching `gfc_ref` chains from the same base object. Component and inquiry refs must match exactly; substring refs defer most overlap handling to string assignment code; array refs are compared dimension by dimension. Full-array shortcuts use `ref_same_as_full_array` and `gfc_full_array_ref_p`; section/section, element/section, and element/element cases dispatch to `check_section_vs_section`, `gfc_check_element_vs_section`, and `gfc_check_element_vs_element`.

`check_section_vs_section` first tries exact range equality through `is_same_range`, then determines stride direction, start/end ordering, disjoint bounds, opposite-direction equal ranges, stride congruence through `gcd`, and forward/backward dependence patterns. Unknown bounds, unknown strides, zero strides, or unsupported arithmetic degrade to `GFC_DEP_OVERLAP`.

Function-call dependency flows through `gfc_check_fncall_dependency`. It iterates actual arguments, optionally aligns them with formal dummy arguments, skips absent arguments and safe `INTENT(IN)` combinations, and delegates to `gfc_check_argument_dependency`. Elemental calls use `gfc_dep_check` modes to decide whether same-range array variables are ignored, warned about, or made temporaries.

`gfc_check_dependency` is recursive over expression shape. Operators recursively check operands; variables compare symbols, equivalence groups, pointer/target alias attributes, derived-type pointer component types, and then reference chains; functions inspect actual arguments; array constructors inspect constructor elements and pessimistically treat iterators as dependencies.

## Dependencies

This file includes `config.h`, `system.h`, `coretypes.h`, `gfortran.h`, `dependency.h`, `constructor.h`, `arith.h`, and `options.h`.

It depends heavily on front-end helpers and globals declared outside this file: `gfc_internal_error`, `gfc_warning`, `gfc_expr_attr`, `gfc_compare_types`, `gfc_constructor_first`, `gfc_constructor_next`, `gfc_expr_walker`, `gfc_traverse_expr`, `gfc_inline_intrinsic_function_p`, `gfc_current_ns`, `flag_coarray`, `gfc_get_int_expr`, and `gfc_free_expr`. Arithmetic is performed with GMP/MPFR/MPC values stored in `gfc_expr` constants.

## Integration Points

- Assignment, `WHERE`, `FORALL`, and array syntax lowering can call `gfc_check_dependency` and `gfc_dep_resolver` to decide whether temporaries or reversed loops are required.
- Elemental and transformational procedure argument handling uses `gfc_check_fncall_dependency` to avoid argument interference when `INTENT(OUT)` or `INTENT(INOUT)` actuals overlap other actuals.
- OpenMP lowering uses `gfc_omp_expr_prefix_same` to decide whether two mapped expressions refer to the same base/prefix.
- Transpose and future non-copying intrinsics integrate through `gfc_get_noncopying_intrinsic_argument`; currently only `GFC_ISYM_TRANSPOSE` is recognized.
- Storage association analysis integrates through `gfc_are_equivalenced_arrays`, relying on equivalence lists built elsewhere.
- Function result initialization ordering uses `gfc_function_dependency`.

## Risks

- The analysis is intentionally conservative, but any false negative can miscompile overlapping array assignments or argument aliasing. The highest-risk areas are expression comparison shortcuts, reference-chain depth handling, pointer/target alias pruning, and stride-direction reasoning.
- `gfc_dep_compare_expr` returns several sentinel values with subtly different meanings. Callers must not treat all negative values as simple ordering results.
- `check_section_vs_section` combines symbolic comparisons, explicit array bounds, stride signs, and GMP arithmetic. Missed `mpz_clear` paths or incorrect initialized-result assumptions can leak memory or use invalid values.
- The `gfc_dep_resolver` reverse-loop state is mutable and dimension-indexed only for scalarizer loops, not element dimensions; changes here can disturb vectorization or scalarization direction.
- Coarray handling is conservative and contains early exits tied to `flag_coarray`; changes need care to avoid cross-image alias assumptions.
- Dummy argument identity deliberately compares names in some cases rather than symbol pointers, matching existing front-end behavior but making refactors around dummy symbols risky.

## Test and Build Signals

- Build signal: this file is part of the Fortran front-end and must compile with the rest of `gcc/fortran`; signature drift must match `dependency.h` and declarations in `gfortran.h`.
- Dependency behavior is best exercised by Fortran tests involving array assignments such as `a(1:n-1)=a(2:n)`, negative strides, vector subscripts, full-array sections, `TRANSPOSE`, pointer/target aliasing, equivalence, and elemental procedure actual-argument overlap.
- OpenMP tests should cover map/target expressions with equal and non-equal prefixes, including full-array references and component references.
- Diagnostic signal: some elemental overlap cases intentionally emit `gfc_warning`; tests should check both generated temporaries and warnings where applicable.
- Regression risk is usually visible as wrong-code, missing temporary creation, unexpected temporary creation, or changed dump output from later translation stages rather than direct unit-test failures inside this file.
