# Research: sources/gcc/gcc/fortran/target-memory.h

## Purpose
`sources/gcc/gcc/fortran/target-memory.h` declares the public interface for the Fortran front end’s target-memory encoding/decoding helpers. It exposes the routines that other front-end translation and folding units use to size, serialize, deserialize, reinterpret, and merge target representations of constant expressions.

## Important APIs/Data Structures
- Conversion entry point: `gfc_convert_boz(gfc_expr *, gfc_typespec *)`.
- Size queries: `gfc_element_size(gfc_expr *, size_t *)` and `gfc_target_expr_size(gfc_expr *, size_t *)`.
- Encoding APIs: `gfc_encode_character(...)` and `gfc_target_encode_expr(gfc_expr *, unsigned char *, size_t)`.
- Decoding APIs: `gfc_interpret_integer`, `gfc_interpret_float`, `gfc_interpret_complex`, `gfc_interpret_logical`, `gfc_interpret_character`, `gfc_interpret_derived`, and `gfc_target_interpret_expr`.
- Initializer merge API: `gfc_merge_initializers(const gfc_typespec &, gfc_expr *, locus *, unsigned char *, unsigned char *, size_t)`.
- The signatures show the module’s core contracts revolve around `gfc_expr`, `gfc_typespec`, `locus`, raw `unsigned char *` buffers, and GMP/MPFR/MPC numeric containers.

## Control Flow
- This header contains declarations only, so its control flow is architectural rather than executable.
- Callers first size expressions with `gfc_element_size` or `gfc_target_expr_size`, then allocate a buffer and serialize with `gfc_target_encode_expr` or `gfc_encode_character`.
- The inverse flow reads target buffers back into constant trees with one of the `gfc_interpret_*` routines or the generic `gfc_target_interpret_expr`.
- `gfc_merge_initializers` sits beside the encode/decode pipeline and supports bytewise overlay of multiple constant initializers.
- `gfc_convert_boz` is a reinterpretation helper for semantic paths that need to transfer raw integer bit patterns into another target type.

## Dependencies
- The header depends on prior visibility of GCC/Fortran front-end types such as `gfc_expr`, `gfc_typespec`, `locus`, `gfc_char_t`, `HOST_WIDE_INT`, `mpz_t`, `mpfr_t`, and `mpc_t`.
- Its include guard `GFC_TARGET_MEMORY_H` makes it safe to include from multiple front-end translation units.
- Because it declares cross-module services rather than defining them, the real implementation dependency is `target-memory.cc`.

## Integration Points
- `trans-common.cc` is called out explicitly in the comment on `gfc_merge_initializers`, making this header part of the initializer-lowering boundary.
- Any front-end code that folds constants, materializes module data, or reconstructs target images from byte buffers needs these declarations.
- The separation of generic and type-specific interpret functions suggests both low-level consumers and higher-level generic callers exist elsewhere in the Fortran front end.

## Risks
- The header is small, so its main risk is interface drift: if implementation behavior changes without matching declaration/comment updates, downstream users can rely on the wrong contract.
- One visible example is the comment `Convert a BOZ to REAL or COMPLEX`, while the current implementation in `target-memory.cc` asserts `BT_REAL`; that mismatch is a maintenance signal.
- The buffer-oriented API gives callers full responsibility for allocating enough storage and passing matching types, so misuse elsewhere can lead to silent corruption rather than local compile-time failures.

## Test/Build Signals
- This file contributes no runtime logic, so testing signal is indirect: successful compilation of Fortran front-end units including this header validates declaration completeness and type consistency.
- Any regression in `target-memory.cc` consumers will surface through build breaks or target-memory tests rather than through standalone header tests.
- Commented integration with `trans-common.cc` suggests initializer-merging regressions are one concrete downstream area to watch.
