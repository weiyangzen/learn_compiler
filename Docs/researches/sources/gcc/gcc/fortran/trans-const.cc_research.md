# Research: sources/gcc/gcc/fortran/trans-const.cc

## Purpose
`trans-const.cc` converts Fortran constant values and constant-like initializer expressions into GCC `tree` nodes. It handles integer, unsigned, real, complex, logical, character, and Hollerith constants; bridges GMP/MPFR/MPC frontend representations to backend constants; constructs string constants in target character kinds; initializes cached rank constants; and adapts simplified expression state (`gfc_se`) for callers that need constants either as values or addresses.

## Important APIs/data structures
- `gfc_rank_cst` is a global cache of integer constants `0..GFC_MAX_DIMENSIONS`, initialized by `gfc_init_constants` and exposed through `gfc_index_zero_node` / `gfc_index_one_node` macros in the header.
- Primitive builders: `gfc_build_const`, `gfc_build_string_const`, `gfc_build_wide_string_const`, `gfc_build_cstring_const`, and `gfc_build_localized_cstring_const`.
- Conversion bridges: `gfc_conv_mpz_to_tree`, `gfc_conv_mpz_unsigned_to_tree`, `gfc_conv_mpz_to_tree_type`, `gfc_conv_tree_to_mpz`, `gfc_conv_mpfr_to_tree`, and `gfc_conv_tree_to_mpfr`.
- Floating special-value helpers: `gfc_build_inf_or_huge` and `gfc_build_nan`.
- Character-length and initializer helpers: `gfc_conv_const_charlen` and `gfc_conv_string_init`.
- Main lowering entry points: `gfc_conv_constant_to_tree` for direct constant translation and `gfc_conv_constant` for integration with `gfc_se`.

## Control flow
The file has two primary flows. The first is direct constant construction. `gfc_conv_constant_to_tree` asserts `EXPR_CONSTANT`, then switches on `expr->ts.type`. For integer, real, logical, and complex constants it either respects a prescribed byte representation by building a string and `VIEW_CONVERT_EXPR`ing it to the target type, or it converts semantic values from GMP/MPFR/MPC storage. Character constants go through `gfc_build_wide_string_const`, Hollerith through `gfc_build_string_const`, and unexpected types terminate at `gcc_unreachable`.

The second flow is `gfc_conv_constant`, which adapts constant lowering into a `gfc_se`. It first special-cases ISO C binding null pointer/funptr intrinsics by synthesizing a zero constant. If the expression is not constant, it emits a frontend error and substitutes zero to keep translation moving. If a scalarization `ss` entry already carries a cached scalar constant, it reuses that value and advances the chain. Otherwise it calls `gfc_conv_constant_to_tree`, records string length for character constants, and, when `se->want_pointer` is set, converts the result into an addressable representation through either `gfc_conv_string_parameter` or `gfc_build_addr_expr` plus `gfc_trans_force_lval`.

The helper routines are straightforward but important: `gfc_build_const` converts a numeric `INT_CST` into integer, real, or complex form depending on destination type; string builders construct GCC array-typed string constants and set `TYPE_STRING_FLAG`; `gfc_conv_string_init` pads or truncates static initializer strings to a requested length; and `gfc_conv_const_charlen` populates `backend_decl` only when a character length expression is already constant.

## Dependencies
- GCC tree and folding infrastructure: `tree`, `convert`, `build_real`, `build_complex`, `build_string`, `fold_build1_loc`, `fold_convert`, type builders, and real constant helpers.
- Fortran frontend semantic data: `gfc_expr`, `gfc_charlen`, type/kind tables, `gfc_se`, `gfc_ss`, and ISO C binding intrinsic identifiers.
- Numeric libraries: GMP via `mpz_t`, MPFR via `mpfr_t/mpfr_ptr`, and MPC accessors for complex parts.
- Type translation helpers from surrounding frontend code: `gfc_get_int_type`, `gfc_get_unsigned_type`, `gfc_get_real_type`, `gfc_get_complex_type`, `gfc_get_logical_type`, `gfc_get_char_type`, `gfc_typenode_for_spec`, and `gfc_validate_kind`.
- Runtime/locale support is used only for localized C strings through `_()` in `gfc_build_localized_cstring_const`.

## Integration points
- Included widely across the Fortran frontend: `trans-array.cc`, `trans-common.cc`, `trans-decl.cc`, `trans-expr.cc`, `trans-intrinsic.cc`, `trans-io.cc`, `trans-openmp.cc`, `trans-stmt.cc`, `trans-types.cc`, `trans.cc`, `target-memory.cc`, and `f95-lang.cc`.
- `trans-common.cc` relies on `gfc_conv_const_charlen` before computing byte sizes of character entities in common/equivalence layout.
- Expression, intrinsic, and statement lowering use `gfc_build_const` and `gfc_conv_constant_to_tree` to seed typed zero/one constants, directive operands, static initializer values, and argument lowering.
- `gfc_rank_cst` is shared infrastructure for descriptor and dimension code elsewhere in array lowering.

## Risks
- Representation-string handling is intentionally low-level. Building a byte string and `VIEW_CONVERT_EXPR`ing it into the target type preserves exact bit patterns, but any mismatch between representation length and target type layout would surface as wrong constants rather than obvious type errors.
- `gfc_conv_constant` degrades non-constant initializers to a diagnostic plus zero. That keeps compilation progressing but can mask later assumptions if callers do not notice the emitted error.
- Character-kind encoding depends on `gfc_encode_character` and kind metadata. Errors here would affect static initializers, string literals, and interoperability behavior.
- Logical constants with arbitrary bit patterns trigger only a warning for nonzero/nonone representations, reflecting undefined-result semantics rather than rejecting the construct.
- Pointer-wanted handling depends on lvalue forcing and string-parameter conversion; incorrect use can yield non-addressable trees or lifetime issues for temporaries.

## Test/build signals
- Build-time interface signals include the header-exported function set and use from many translation units, so signature drift is detected quickly during frontend compilation.
- Compiler diagnostics in this file are direct regression targets: the "non-constant initialization expression" error and the warning for assigning values other than `0` or `1` to `LOGICAL`.
- Functional test coverage should include wide-character constants, exact-bit-representation constants, NaN and infinity generation, ISO C null pointer intrinsics in constant contexts, padded/truncated character initializers, logical bit-pattern conversions, and `want_pointer` code paths.
- Recent ChangeLog entries in 2024-2025 mention unsigned constant support and `want_pointer` handling, which signals these paths are active maintenance areas.
