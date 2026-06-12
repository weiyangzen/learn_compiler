# Research: sources/gcc/gcc/fortran/trans-const.h

## Purpose
`trans-const.h` declares the constant-translation interface used by the GCC Fortran frontend. It is the contract layer for converting frontend numeric and character constant representations into backend `tree` constants, constructing special floating values and strings, initializing cached dimension constants, and exposing helpers that other translator modules use when they need compile-time literal materialization.

## Important APIs/data structures
- Integer conversion API: `gfc_conv_mpz_to_tree`, `gfc_conv_mpz_unsigned_to_tree`, `gfc_conv_mpz_to_tree_type`, and `gfc_conv_tree_to_mpz`.
- Floating conversion API: `gfc_conv_mpfr_to_tree` and `gfc_conv_tree_to_mpfr`.
- Special-value builders: `gfc_build_inf_or_huge` and `gfc_build_nan`.
- Main literal lowering entry points: `gfc_conv_constant_to_tree` and `gfc_conv_constant`.
- String helpers: `gfc_build_string_const`, `gfc_build_wide_string_const`, `gfc_build_cstring_const`, `gfc_build_localized_cstring_const`, and `gfc_conv_string_init`.
- Character metadata helper: `gfc_conv_const_charlen`.
- Cached constant state: exported `gfc_rank_cst` plus convenience macros `gfc_index_zero_node` and `gfc_index_one_node`.

## Control flow
The header itself contains no executable logic, but it defines the intended call flow for constant handling. Callers that only need a `tree` literal use `gfc_conv_constant_to_tree`; callers translating into a `gfc_se` use `gfc_conv_constant`. Type-bridge helpers support lower-level conversions to and from GMP/MPFR storage. Modules that need stable dimension constants call `gfc_init_constants` early and then consume `gfc_rank_cst` through the exported macros. Static initializer construction and character-length precomputation route through `gfc_conv_string_init` and `gfc_conv_const_charlen`.

## Dependencies
- The API depends on GCC `tree` nodes and on GMP/MPFR types (`mpz_t`, `mpfr_t`, `mpfr_ptr`), so includers must already be in the frontend/backend translation environment.
- Frontend semantic types such as `gfc_expr`, `gfc_se`, `gfc_charlen`, `gfc_char_t`, and `GFC_MAX_DIMENSIONS` are assumed to be declared by surrounding frontend headers.
- The exported rank cache ties this header to array lowering code that expects small integer constants to be shared rather than rebuilt repeatedly.

## Integration points
- Included throughout the Fortran frontend, especially by modules that lower expressions, statements, arrays, intrinsics, declarations, type metadata, OpenMP clauses, and target-memory initialization.
- `trans-common.cc` uses the character-length helper during common/equivalence layout, while `trans-expr.cc`, `trans-intrinsic.cc`, and `trans-stmt.cc` use the typed constant builders and constant translators for IR construction.
- `target-memory.cc` includes this header because overlapping initializer handling depends on the same constant-conversion vocabulary.
- `config-lang.in` lists `trans-const.h` in GCC's GTY-related language file set, which makes the header part of the frontend build configuration surface.

## Risks
- This header is a small but high-fanout interface: even minor signature changes can ripple across most of the Fortran translator.
- The distinction between semantic conversion (`gfc_conv_constant_to_tree`) and `gfc_se` integration (`gfc_conv_constant`) is subtle; misuse at call sites can lose string-length state or pointer conversion behavior.
- Macros `gfc_index_zero_node` and `gfc_index_one_node` depend on `gfc_init_constants` having run, so incorrect initialization ordering could expose null or uninitialized cached trees.
- Because the header exposes both signed and unsigned GMP conversions, callers must pick the correct API to avoid silently mis-typed constants.

## Test/build signals
- The header’s primary build signal is breadth of inclusion: frontend compilation will quickly fail if declarations drift from `trans-const.cc` implementations or from user modules.
- Runtime/semantic signals come indirectly from tests for constant folding, character initialization, array descriptor rank handling, and common/equivalence character sizing, all of which rely on this interface.
- ChangeLog references in 2024-2025 show the interface is still evolving, particularly around unsigned constants and constant lowering behavior, so edits here should be accompanied by regression checks in those areas.
