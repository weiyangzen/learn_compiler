# Research: sources/gcc/gcc/fortran/arith.h

## Purpose
This header declares the GNU Fortran front-end arithmetic and constant-conversion API implemented by `arith.cc`. It is the public contract other Fortran front-end files use for range checks, constant folding, comparisons, and conversions among intrinsic constant types.

## Important APIs/Data Structures
- MP/model helpers: `gfc_mpfr_to_mpz`, `gfc_set_model_kind`, and `gfc_set_model`.
- Range and comparison APIs: `gfc_range_check`, `gfc_compare_expr`, `gfc_compare_string`, and `gfc_compare_with_Cstring`.
- Constant-folding APIs for expression trees: `gfc_parentheses`, `gfc_uplus`, `gfc_uminus`, arithmetic operators, concatenation, logical operators, equivalence operators, and relational operators.
- Conversion APIs for integer, unsigned, real, complex, logical, Hollerith, and character constants.
- Main data types are declared elsewhere but threaded through this interface: `gfc_expr`, `gfc_intrinsic_op`, `arith`, `mpz_t`, `mpfr_t`, and `locus`.

## Control Flow
This header has no runtime control flow. The intended flow is that parsing, resolution, or simplification code builds `gfc_expr` trees and then calls these functions to fold or convert them. Arithmetic wrappers return a folded `gfc_expr *` when possible, while conversion functions return a new converted constant or `NULL` if the conversion is not applicable or fails.

## Dependencies
- Requires GNU Fortran front-end type definitions for `gfc_expr`, `arith`, `gfc_intrinsic_op`, and `locus`.
- Requires GMP/MPFR types `mpz_t` and `mpfr_t` through the surrounding Fortran front-end includes.
- The implementation depends on `arith.cc`, but callers only see this declaration surface.

## Integration Points
- Expression simplification and semantic resolution use the folding functions to reduce intrinsic operators.
- Constant conversion machinery calls the typed conversion routines during assignment, intrinsic evaluation, constructor normalization, and type coercion.
- Range checking integrates with diagnostics and kind tables managed by the Fortran front end.
- String comparison helpers support front-end matching and compile-time comparison logic without exposing implementation details.

## Risks
- The header groups many conversion functions with similar names; wiring the wrong converter can silently produce the wrong destination type or warning behavior.
- Most functions take mutable `gfc_expr *` values, and implementations may allocate, copy, or adjust expressions; callers must respect ownership conventions from the implementation.
- The API assumes the caller has already included the front-end definitions that provide MP and Fortran types; include-order drift can surface as build failures.
- Any signature change has wide impact across Fortran parsing, resolution, simplification, and intrinsic handling.

## Test/Build Signals
- Build signal: Fortran front-end compilation catches declaration/definition mismatch between this header and `arith.cc`.
- Folding tests should cover each public operator wrapper, including scalar constants and array constructors.
- Conversion tests should exercise every declared source/destination family, especially unsigned, Hollerith, character, and logical conversions.
- Comparison tests should cover intrinsic relational operators, Fortran character comparison, and C-string comparison with case-sensitive and case-insensitive modes.
