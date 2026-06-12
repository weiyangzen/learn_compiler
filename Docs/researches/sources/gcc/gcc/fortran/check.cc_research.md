# Research: sources/gcc/gcc/fortran/check.cc

## Purpose

`check.cc` implements the gfortran front end's argument-validation layer for intrinsic functions and intrinsic subroutines. By the time these routines run, intrinsic dispatch has already established required-argument presence, sorted named arguments into canonical order, and inserted `NULL` entries for omitted optional arguments. This file then enforces the detailed Fortran and GNU-extension rules for actual arguments: type, kind, rank, scalar/array shape, definability, optionality, coarray legality, C interoperability, BOZ literal placement and conversion, and standards-version gates.

The exported entry points are mostly named `gfc_check_*` and are called from the intrinsic registry/matching machinery. They return `true` when an intrinsic call remains a viable match and `false` after issuing a diagnostic or rejecting a generic candidate. A smaller set of utility exports, such as `gfc_boz2int`, `gfc_boz2real`, `gfc_check_same_strlen`, `gfc_calculate_transfer_sizes`, and `gfc_invalid_unsigned_ops`, are shared with simplification or resolution code.

## Important APIs/data structures

- Core expression and type objects:
  - `gfc_expr` is the main input object. Checks read and sometimes mutate `expr_type`, `ts`, `rank`, `corank`, `ref`, `symtree`, constructors, and literal values.
  - `gfc_typespec` (`e->ts`) carries `bt` type tags such as `BT_INTEGER`, `BT_REAL`, `BT_COMPLEX`, `BT_CHARACTER`, `BT_LOGICAL`, `BT_DERIVED`, `BT_CLASS`, `BT_BOZ`, `BT_UNSIGNED`, and `BT_PROCEDURE`.
  - `symbol_attribute`, `gfc_symbol`, `gfc_ref`, `gfc_array_ref`, `gfc_actual_arglist`, `gfc_constructor`, and `gfc_charlen` are used for pointer/allocatable/target checks, component and array references, argument-list rewrites, constant array inspection, and character-length checks.
- Intrinsic diagnostic context:
  - `gfc_current_intrinsic`, `gfc_current_intrinsic_arg[]`, and `gfc_current_intrinsic_where` provide the current intrinsic name, formal argument names, intents, and source locations for diagnostics.
  - Diagnostics use `gfc_error`, `gfc_warning`, `gfc_fatal_error`, `gfc_internal_error`, `gfc_notify_std`, and `gfc_notification_std`.
- BOZ conversion helpers:
  - `gfc_invalid_boz`, `illegal_boz_arg`, `boz_args_check`, `is_boz_constant`, `reset_boz`.
  - `gfc_boz2int`, `gfc_boz2uint`, and `gfc_boz2real` convert BOZ literals into typed integer, unsigned, or real constants. The real path uses `oct2bin`, `hex2bin`, `bin2real`, MPFR, GMP `mpz_t`, and `gfc_convert_boz`.
- Reusable predicates:
  - Type/rank/shape checks: `type_check`, `type_check2`, `numeric_check`, `int_or_real_check`, `intrinsic_type_check`, `real_or_complex_check`, `scalar_check`, `array_check`, `rank_check`, `logical_array_check`, `same_type_check`.
  - Attribute and definability checks: `variable_check`, `allocatable_check`, `nonoptional_check`, `coarray_check`, `team_type_check`.
  - Argument-value checks: `kind_check`, `kind_value_check`, `positive_check`, `nonnegative_check`, `less_than_bitsize1`, `less_than_bitsize2`, `less_than_bitsizekind`, `dim_check`, `dim_rank_check`, `dim_corank_check`.
  - Array/string helpers: `identical_dimen_shape`, `gfc_var_strlen`, `gfc_check_same_strlen`, `array_size_check`.
- Intrinsic-family checkers:
  - Numeric/conversion and bit intrinsics: `gfc_check_abs`, `gfc_check_int`, `gfc_check_uint`, `gfc_check_real`, `gfc_check_cmplx`, `gfc_check_complex`, `gfc_check_iand_ieor_ior`, `gfc_check_ibits`, `gfc_check_ishft`, `gfc_check_merge_bits`, `gfc_check_and`, and related helpers.
  - Array transformational/reduction intrinsics: `gfc_check_matmul`, `gfc_check_minloc_maxloc`, `gfc_check_findloc`, `gfc_check_minval_maxval`, `gfc_check_product_sum`, `gfc_check_pack`, `gfc_check_reshape`, `gfc_check_spread`, `gfc_check_transfer`, `gfc_check_reduce`, and `gfc_check_transpose`.
  - Coarray/team intrinsics: `gfc_check_atomic_*`, `gfc_check_co_*`, `gfc_check_image_index`, `gfc_check_num_images`, `gfc_check_team_number`, `gfc_check_this_image`, and `gfc_check_image_status`.
  - C interoperability intrinsics: `gfc_check_c_sizeof`, `gfc_check_c_associated`, `gfc_check_c_f_pointer`, `gfc_check_c_f_procpointer`, `gfc_check_c_funloc`, and `gfc_check_c_loc`.
  - Runtime/GNU subroutine checks: `gfc_check_cpu_time`, `gfc_check_date_and_time`, `gfc_check_random_*`, `gfc_check_system_clock`, file/status intrinsics, timing intrinsics, process/signal intrinsics, and other libgfortran-facing compatibility routines.

## Control flow

The file is organized in layers. The opening layer handles BOZ literals and typed conversion. `gfc_invalid_boz` decides whether invalid BOZ usage is an error or warning under `-fallow-invalid-boz`; illegal BOZ actuals are often reset to integer zero after a diagnostic to reduce follow-on resolver errors. `gfc_boz2int`, `gfc_boz2uint`, and `gfc_boz2real` normalize BOZ strings to the target kind width, pad or truncate, adjust octal leading bits, and then rewrite the `gfc_expr` from `BT_BOZ` into the target typed constant.

The second layer is a library of small predicates. Most intrinsic-specific routines are short sequences of these checks: validate type, scalar or array rank, kind, optionality, definability, and constant argument ranges, then return as soon as a rule fails. These helpers centralize diagnostics so messages consistently identify the intrinsic and formal argument.

The third layer consists of `gfc_check_*` entry points. Simple intrinsics such as `ABS`, `AIMAG`, `COUNT`, `RADIX`, `TRIM`, or `ISNAN` mostly compose the reusable predicates. More complex families add semantic rules:

- Array intrinsics verify conformance, rank constraints, known shape sizes, required permutation properties, and vector sizes when enough constant information is available.
- Reduction-like intrinsics can rewrite ambiguous positional argument lists. `gfc_check_minloc_maxloc`, `gfc_check_findloc`, and `check_reduction` move a positional logical second argument from `DIM` into `MASK` when the call shape means `mask=` was intended, and `MINLOC`/`MAXLOC`/`FINDLOC` synthesize a default `BACK` argument when absent.
- `check_operation` resolves and inspects user-supplied operation functions for `REDUCE` and `CO_REDUCE`. It requires a pure non-intrinsic function with exactly two scalar, nonpointer, nonallocatable arguments, a scalar nonpointer result, compatible type/kind and character length, and matching attributes such as `VALUE`, `TARGET`, and `ASYNCHRONOUS`.
- Coarray collectives and atomics enforce coarray enablement, non-coindexed `A` arguments where required, `INTENT(INOUT)` definability, no vector subscripts, atomic kind requirements, team-type constraints, and `STAT`/`ERRMSG` variable rules.
- C interoperability checks funnel through `is_c_interoperable`, which rejects polymorphic, BOZ, non-`BIND(C)` derived, procedure, coarray, bad character-length, deferred-length, and some assumed-size entities depending on whether the caller is `C_LOC`, `C_F_POINTER`, or `C_SIZEOF`.
- `gfc_check_transfer` validates `SOURCE`, `MOLD`, and optional `SIZE`, then optionally uses `gfc_calculate_transfer_sizes` with target-memory helpers to warn when the result has partly undefined storage under `-Wsurprising`.

Many routines are deliberately permissive when properties are not statically known. For example, shape and size helpers usually reject only provably invalid constant cases and otherwise leave remaining checks to resolution, simplification, or runtime behavior.

## Dependencies

- Included headers:
  - `config.h`, `system.h`, `coretypes.h`, `options.h`
  - `gfortran.h` for AST, symbols, types, namespaces, diagnostics, and frontend option state
  - `intrinsic.h` for intrinsic callback declarations and current-intrinsic context
  - `constructor.h` for array constructor traversal
  - `target-memory.h` for storage-size calculations used by `TRANSFER`
- Numeric libraries and frontend kind tables:
  - GMP `mpz_t` values are used for integer constants, sizes, BOZ wraparound, and bit-size comparisons.
  - MPFR values are used for real constants and BOZ-to-real fallback construction.
  - `gfc_integer_kinds`, `gfc_unsigned_kinds`, `gfc_real_kinds`, `gfc_default_*_kind`, `gfc_atomic_*_kind`, and `gfc_validate_kind` anchor all kind-dependent checks.
- Frontend services used heavily:
  - Type and attribute utilities: `gfc_numeric_ts`, `gfc_compare_types`, `gfc_typename`, `gfc_basic_typename`, `gfc_expr_attr`, `gfc_variable_attr`, `gfc_is_coarray`, `gfc_is_coindexed`, `gfc_has_vector_subscript`.
  - Expression and shape utilities: `gfc_check_init_expr`, `gfc_extract_int`, `gfc_array_size`, `gfc_array_dimen_size`, `gfc_check_conformance`, `gfc_simplify_expr`, `gfc_is_constant_array_expr`, `gfc_constructor_lookup_expr`.
  - Semantic helpers: `gfc_resolve_expr`, `gfc_resolve_sync_stat`, `gfc_set_default_type`, `gfc_check_vardef_context`, `gfc_find_vtab`, `gfc_convert_boz`, `gfc_target_expr_size`, `gfc_element_size`.

## Integration points

- `intrinsic.cc` registers these functions as check callbacks in `gfc_intrinsic_sym` entries. During intrinsic matching, a `false` return rejects a candidate or emits the user-facing diagnostic for an invalid call.
- `simplify.cc` and related constant-folding code rely on exported conversion and sizing helpers, especially BOZ conversion and `gfc_calculate_transfer_sizes`.
- `iresolve.cc` runs after successful checks, so this file establishes invariants that resolvers assume, such as argument type/kind compatibility, legal ranks, and valid optional argument placement.
- Coarray and team checks integrate with ISO_FORTRAN_ENV-derived `team_type`, `-fcoarray` mode, CAF lowering conventions, and sync-stat validation.
- C interoperability checks integrate with ISO_C_BINDING symbols such as `C_PTR`, `C_FUNPTR`, `C_NULL_PTR`, and `C_NULL_FUNPTR`.
- GNU extension and standards behavior is negotiated through global option state: `flag_unsigned`, `flag_allow_invalid_boz`, `warn_surprising`, `flag_coarray`, `gfc_option.allow_std`, and standard masks such as `GFC_STD_F2003`, `GFC_STD_F2008`, `GFC_STD_F2018`, `GFC_STD_F2023`, `GFC_STD_GNU`, and `GFC_STD_F2023_DEL`.

## Risks

- Several checks mutate ASTs or actual-argument lists, not just validate them. BOZ literals are rewritten into typed constants, class array references can be added, default `BACK` arguments can be inserted, and positional `DIM`/`MASK` arguments can be reordered. Bugs here can affect later resolution even when diagnostics look correct.
- The file encodes many standard-version and extension boundaries. A small change to `gfc_notify_std` usage, `flag_unsigned` branching, or BOZ acceptance can alter both strict-standard behavior and GNU-extension compatibility.
- Shape checks intentionally mix hard errors with best-effort static validation. Constant-expression paths must manage GMP values correctly, while unknown-size paths must avoid over-rejecting valid programs.
- C interoperability and coarray rules depend on subtle attribute combinations (`BIND(C)`, `TARGET`, `POINTER`, `ALLOCATABLE`, `VALUE`, `OPTIONAL`, polymorphism, assumed rank/shape, coindexed references). These are high-risk areas for false positives and false negatives.
- Some implementation limits are explicit, such as unsupported polymorphic/allocatable-component arguments for selected coarray collectives. Removing or changing such diagnostics requires synchronized resolver/lowering/runtime support.
- Many routines assume the intrinsic argument list has already been normalized by the registry layer. Calling a checker with unsorted or malformed `gfc_actual_arglist` nodes would make index-based diagnostics and rewrites unsafe.

## Test/build signals

- There are no standalone tests in this source file. Relevant validation comes from the GCC/gfortran testsuite cases for intrinsic argument checking, BOZ literals, standards diagnostics, unsigned support, coarray/team intrinsics, ISO_C_BINDING intrinsics, array transformational intrinsics, and GNU runtime intrinsics.
- Build failures from changes here would likely show up while compiling the gfortran front end because this file directly uses core AST, symbol, kind, GMP, and MPFR APIs.
- Runtime or semantic regressions would more often appear as changed diagnostics, wrong generic overload selection, missed warnings, or resolver/lowering failures after a call passed validation.
- Particularly valuable regression signals would cover `TRANSFER` storage-size warnings, `RESHAPE`/`PACK`/`MATMUL` shape validation, `MINLOC`/`FINDLOC` argument-list rewrites, `REDUCE` operation procedure validation, BOZ conversion edge cases, `C_LOC`/`C_F_POINTER` interoperability exceptions, and coarray-disabled diagnostics.
- I did not run a build or tests for this report; the signal is static source inspection only.
