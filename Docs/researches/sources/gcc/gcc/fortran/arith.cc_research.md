# Research: sources/gcc/gcc/fortran/arith.cc

## Purpose
This file implements GNU Fortran front-end arithmetic on target constants using GMP, MPFR, and MPC. It initializes model ranges, checks constant ranges, folds unary and binary intrinsic operations, compares constants, reduces array constructors element-wise, and converts constant expressions between Fortran intrinsic types.

## Important APIs/Data Structures
- Global state: `bool gfc_seen_div0` records divide-by-zero sightings during folding.
- Initialization and model helpers: `gfc_arith_init_1`, `gfc_arith_done_1`, `gfc_set_model_kind`, `gfc_set_model`, and `gfc_mpfr_to_mpz`.
- Range and diagnostics: `gfc_arith_error`, `is_hard_arith_error`, `gfc_check_integer_range`, `gfc_check_unsigned_range`, `gfc_check_real_range`, `gfc_check_character_range`, `gfc_range_check`, `check_result`, and `arith_error`.
- Folding kernels: `gfc_arith_uminus`, `gfc_arith_plus`, `gfc_arith_minus`, `gfc_arith_times`, `gfc_arith_divide`, `arith_power`, `gfc_arith_concat`, logical operators, and relational operators.
- Reduction drivers: `reduce_unary`, `reduce_binary_ac`, `reduce_binary_ca`, `reduce_binary_aa`, `reduce_binary`, `eval_intrinsic`, `reduce_binary0`, and `eval_type_intrinsic0`.
- Public expression wrappers: `gfc_parentheses`, `gfc_uplus`, `gfc_uminus`, `gfc_add`, `gfc_subtract`, `gfc_multiply`, `gfc_divide`, `gfc_power`, `gfc_concat`, logical wrappers, and comparison wrappers.
- Conversion APIs: integer, unsigned, real, complex, logical, Hollerith, and character conversion functions declared in `arith.h`.

## Control Flow
Arithmetic setup starts in `gfc_arith_init_1`, which computes huge/min/range metadata for supported integer, unsigned, and real kinds with MP types. Cleanup reverses those allocations in `gfc_arith_done_1`.

Public folding wrappers call `eval_intrinsic` with the appropriate intrinsic operator and evaluator function. `eval_intrinsic` validates operand categories, chooses the result type, and either reduces constants/array constructors or creates a runtime operator expression for later resolution. Scalar constants are passed directly to the relevant `gfc_arith_*` function. Array constructors are reduced recursively so elemental operations apply across constant arrays and scalar-array combinations.

Each scalar arithmetic function creates a new constant expression, performs the operation through GMP/MPFR/MPC, range-checks the result, and returns either a result expression or an arithmetic status. `check_result` allows recoverable conditions such as underflow or asymmetric integer warnings while freeing failed hard-error results.

Conversion functions validate the source type, allocate a constant expression of the destination type/kind, perform the MP or target-memory interpretation conversion, check ranges, emit warnings for truncation or value changes, and return `NULL` on invalid hard conversions.

## Dependencies
- GNU Fortran front-end structures and helpers from `gfortran.h`, including `gfc_expr`, `gfc_typespec`, `locus`, kind tables, expression allocation/freeing, simplification, diagnostics, and type predicates.
- Public declarations from `arith.h`.
- Target-memory conversion helpers from `target-memory.h` for Hollerith and character reinterpretation.
- Constructor traversal helpers from `constructor.h`.
- GMP, MPFR, and MPC through `mpz_t`, `mpfr_t`, `mpc_t`, and related operations.
- Option globals such as `pedantic`, `warn_underflow`, `warn_conversion`, `warn_conversion_extra`, and range-check behavior.

## Integration Points
- Constant folding in expression parsing/resolution calls the public `gfc_*` arithmetic wrappers.
- Array constructor simplification integrates with `gfc_constructor_*` helpers and `gfc_check_conformance`.
- Diagnostics integrate with the Fortran front end through `gfc_error`, `gfc_warning`, `gfc_warning_now`, and `gfc_internal_error`.
- Hollerith and character conversions integrate with target representation helpers rather than host-native casts.
- The header `arith.h` exposes these routines to other Fortran front-end files.

## Risks
- The file must model target arithmetic on the host. Incorrect MP precision, range metadata, or target-memory interpretation can create wrong folded constants.
- Distinguishing hard arithmetic errors from recoverable range conditions is subtle; freeing or keeping results incorrectly can lose diagnostics or keep invalid expressions.
- Unsigned constants are reduced modulo kind range in some paths, while pedantic mode rejects unsigned negation. Those policy differences are easy to disturb.
- Array-constructor reduction recursively copies and replaces expressions; leaks or double frees are possible if a new reduction path mishandles `gfc_replace_expr` and constructor cleanup.
- Conversion warnings depend on exact comparisons after rounding/truncation, so warning behavior can regress even when folded values look correct.

## Test/Build Signals
- Build signal: successful Fortran front-end compilation validates the `arith.h` contract, MP library use, and helper declarations.
- Constant-folding tests should cover integer/unsigned overflow, real underflow/overflow/NaN, complex arithmetic, division by zero, power corner cases, logical operators, comparisons, and character concatenation.
- Conversion tests should cover value-changing conversions, imaginary-part discard, Hollerith/character reinterpretation, unsigned truncation, and warning option combinations.
- Array tests should cover scalar-array and array-array elemental folding, zero-size arrays, shape conformance errors, and nested constructors.
