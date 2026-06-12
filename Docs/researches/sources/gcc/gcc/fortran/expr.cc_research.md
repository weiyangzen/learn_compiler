# Research: sources/gcc/gcc/fortran/expr.cc

## Purpose

`expr.cc` is the central utility and semantic-checking file for GNU Fortran expression trees. It allocates, copies, frees, simplifies, and validates `gfc_expr` nodes and their attached reference chains, constructors, shapes, argument lists, and type specifications. The file also implements checks for initialization expressions, specification expressions, ordinary assignment, pointer assignment, variable-definition contexts, default initialization, coarray queries, contiguity queries, and parameterized derived type helpers.

The file sits between parsing/resolution and translation: parser and resolver code build `gfc_expr` trees, this file normalizes or rejects them according to Fortran rules, and later translation code relies on the resulting expression shape, type, references, and initializer structure.

## Important APIs and Data Structures

- `gfc_expr` is the dominant structure. Constructors such as `gfc_get_expr`, `gfc_get_array_expr`, `gfc_get_null_expr`, `gfc_get_operator_expr`, `gfc_get_conditional_expr`, `gfc_get_structure_constructor_expr`, `gfc_get_constant_expr`, `gfc_get_character_expr`, `gfc_get_int_expr`, `gfc_get_unsigned_expr`, `gfc_get_logical_expr`, and `gfc_get_iokind_expr` create initialized expression nodes for specific expression classes.
- `gfc_copy_expr`, `gfc_free_expr`, `gfc_replace_expr`, `gfc_copy_actual_arglist`, `gfc_free_actual_arglist`, `gfc_copy_ref`, `gfc_free_ref_list`, `gfc_copy_shape`, `gfc_free_shape`, and `gfc_copy_shape_excluding` define ownership and recursive lifetime behavior for expression subtrees.
- Constants use GMP/MPFR/MPC state: integer and unsigned constants use `mpz_t`, real constants use `mpfr_t`, and complex constants use `mpc_t`. Copy/free paths must initialize, clone, and clear those fields according to `ts.type`.
- Reference chains use `gfc_ref` with `REF_ARRAY`, `REF_COMPONENT`, `REF_SUBSTRING`, and `REF_INQUIRY`. Array refs contain bounds, strides, dimension kinds, coarray metadata, team/stat expressions, and array specs.
- Constructors use `gfc_constructor_base` and `gfc_constructor`; helpers from `constructor.h` are used for constructor copy, traversal, lookup, append, expansion, and validation.
- Type and attribute decisions rely on `gfc_typespec`, `symbol_attribute`, `gfc_symbol`, `gfc_component`, `gfc_namespace`, `gfc_actual_arglist`, `gfc_array_spec`, and intrinsic metadata such as `gfc_intrinsic_sym` and `gfc_isym_id`.

## Control Flow

Expression creation is mostly direct: each `gfc_get_*` routine calls `gfc_get_expr` or `gfc_get_constant_expr`, fills `expr_type`, `ts`, `where`, rank/shape/ref fields, and initializes value storage when required. Constant expression creation rejects a null locus and selectively initializes `mpz`, `mpfr`, or `mpc` storage.

Copy and free are recursive and type-dispatched. `gfc_copy_expr` shallow-copies the node first, then deep-copies owned subobjects: numeric state, character strings, BOZ strings, actual argument lists, constructors, shapes, refs, and PDT parameter lists. `free_expr0` mirrors this by freeing type-specific constant storage, subexpressions, constructors, shape arrays, refs, and parameter lists before zeroing the node. `gfc_replace_expr` frees the destination internals, moves the source node body into it, and frees the source shell.

Simplification flows through `gfc_simplify_expr`. It recursively simplifies operands, actual arguments, reference bounds, substring bounds, constructor elements, and parameter variables. Intrinsic operators are reduced by `simplify_intrinsic_op`, which calls arithmetic and logical folding helpers such as `gfc_add`, `gfc_power`, `gfc_concat`, and comparison helpers when operands are constant. Conditional expressions fold to the chosen branch when the condition is constant. Constructor references are simplified by `simplify_const_ref`, which can pull elements, sections, components, substrings, and inquiry refs out of constant constructors.

Initialization-expression checking is handled by `gfc_check_init_expr`, `gfc_reduce_init_expr`, and `gfc_match_init_expr`. The control path resolves the expression, checks the expression class, validates which intrinsic calls are permitted, scalarizes elemental intrinsic calls over constant arrays when possible, expands array constructors, and reduces valid expressions to constants or constructor constants. Related helpers include `check_inquiry`, `check_transformational`, `check_null`, `check_elemental`, and `check_conversion`.

Specification-expression checking flows through `gfc_specification_expr` and `check_restricted`. These routines require integer scalar expressions, simplify them, validate variable admissibility, require pure specification functions, and recurse through arguments and reference chains.

Assignment checking is split between `gfc_check_assign` for ordinary assignments and `gfc_check_pointer_assign` for data/procedure pointer assignment. Ordinary assignment checks lvalue validity, procedure-result edge cases, rank conformance, NULL and BOZ rules, PDT parameter compatibility, type compatibility, DATA-statement conversions, character-kind conversions, and optional conversion insertion. Pointer assignment checks lvalue pointer/procedure-pointer status, bounds remapping, procedure interface compatibility, target rank/type/kind, TARGET/POINTER requirements, initialization-expression target restrictions, PURE/PROTECTED/coindexed/vector-subscript restrictions, contiguity for `CONTIGUOUS` pointers, and target lifetime warnings.

Default initializer generation uses `gfc_build_init_expr`, `gfc_build_default_init_expr`, `gfc_apply_init`, `gfc_has_default_initializer`, `gfc_default_initializer`, and `gfc_generate_initializer`. It builds scalar initializer constants from command-line initialization flags, handles character padding/repeat expressions, recursively builds derived/class/union component constructors, and emits NULL placeholders for allocatable/pointer-like components or union-wide initialization.

Later helpers provide expression construction and traversal services. `gfc_get_variable_expr`, `gfc_add_full_array_ref`, `gfc_lval_expr_from_sym`, and `gfc_get_full_arrayspec_from_expr` create or inspect variable lvalues. `gfc_traverse_expr` recursively walks expressions, constructor iterators, argument lists, reference bounds, component array specs, and character length expressions. `gfc_expr_set_symbols_referenced`, `gfc_expr_check_typed`, `gfc_derived_parameter_expr`, and `gfc_spec_list_type` build on traversal.

The final section supplies query helpers for coarrays, ultimate allocatable/pointer components, contiguity, intrinsic-call construction, variable-definition contexts, PDT component initializers, and recursive parameterized-component detection.

## Dependencies

- Local Fortran frontend headers: `gfortran.h`, `arith.h`, `match.h`, `target-memory.h`, and `constructor.h`.
- GCC common headers: `config.h`, `system.h`, `coretypes.h`, `options.h`, and `tree.h`.
- Arithmetic and conversion helpers from the Fortran frontend: `gfc_add`, `gfc_power`, `gfc_convert_type`, `gfc_convert_type_warn`, `gfc_convert_chartype`, BOZ conversion helpers, intrinsic lookup/interface helpers, constructor helpers, array-size/dependency helpers, resolver helpers, diagnostics, and standard-notification routines.
- Global frontend state and options such as `gfc_current_locus`, `gfc_current_ns`, `gfc_init_expr_flag`, `gfc_seen_div0`, `gfc_option`, `flag_init_derived`, `flag_max_array_constructor`, `flag_coarray`, `warn_surprising`, `warn_target_lifetime`, and `flag_dec_char_conversions`.
- GMP/MPFR/MPC-backed numeric values are manipulated through `mpz_*`, `mpfr_*`, `mpc_*`, and GCC wide-int helpers.

## Integration Points

- Parser entry points call `gfc_match_init_expr` and construct expressions through the `gfc_get_*` APIs.
- Resolution calls `gfc_simplify_expr`, `gfc_reduce_init_expr`, `gfc_check_init_expr`, `gfc_specification_expr`, `gfc_check_assign`, `gfc_check_pointer_assign`, and `gfc_check_vardef_context` to enforce language rules before translation.
- Constructor, declaration, and type-resolution code use `gfc_check_assign_symbol`, default initializer helpers, PDT helpers, and parameter-list classification.
- OpenMP/OpenACC/coarray-related lowering can use `gfc_is_coindexed`, `gfc_is_coarray`, `gfc_find_team_co`, `gfc_find_stat_co`, and contiguity helpers.
- Translation code can rely on expression traversal and query helpers for referenced-symbol marking, procedure pointer components, full-array refs, intrinsic-call construction, and descriptor/contiguity decisions.

## Risks

- Ownership is subtle. Many paths move expression internals without deep-copying (`gfc_replace_expr`, constructor extraction, simplification), so double-free, leaks, or dangling refs are likely if new code does not preserve the file's ownership conventions.
- Constant numeric values require matched initialization and clearing for `mpz_t`, `mpfr_t`, and `mpc_t`; shallow copies of constants are unsafe unless immediately repaired.
- Simplification mutates expressions in place and can remove refs or constructors. Callers that keep pointers into an expression subtree can be invalidated.
- Initialization and specification expression rules are standard-version-sensitive. New intrinsic support must update the correct allowlist and standard diagnostics rather than only adding simplification logic.
- Array-section extraction from constructors uses compile-time bounds, shape, and `flag_max_array_constructor`; large or partially unknown constructors can fail or emit diagnostics.
- Pointer assignment combines data-pointer, procedure-pointer, coarray, contiguity, PURE, PROTECTED, and initialization-expression rules. Small changes can cause behavioral regressions across unrelated language features.
- Several helpers depend on globals such as `gfc_current_ns`, `gfc_init_expr_flag`, and option flags, making behavior context-sensitive and harder to test in isolation.

## Test/Build Signals

- This file is built as part of the GCC Fortran frontend; compile failures often surface as C++ errors in `gcc/fortran/expr.cc` or unresolved frontend symbols.
- Regression signals should come from Fortran tests that cover constant folding, initialization expressions, array constructors and sections, specification expressions, DATA/BOZ assignment, pointer and procedure pointer assignment, coarray references, PDT parameters, default initialization, and contiguity diagnostics.
- Useful behavioral checks include valid and invalid initializers, standard-mode diagnostics for F95/F2003/F2008/F2018/F2023/F202Y features, `-finit-*` options, `-fmax-array-constructor`, `-fcoarray=single`, `-Wsurprising`, `-Wtarget-lifetime`, and `-Wextra`.
- Memory-safety-sensitive changes should be exercised with expressions containing character constants, BOZ literals, nested constructors, substring refs, inquiry refs, complex constants, and constructor sections because those paths allocate and transfer ownership heavily.
