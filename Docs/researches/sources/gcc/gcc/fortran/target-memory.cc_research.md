# Research: sources/gcc/gcc/fortran/target-memory.cc

## Purpose
`sources/gcc/gcc/fortran/target-memory.cc` implements target-memory simulation for Fortran constant expressions. It can compute target storage sizes, encode expressions into target byte buffers, decode target buffers back into constant-expression trees, merge overlapping equivalence initializers, and reinterpret BOZ integer bit patterns as floating-point target values.

## Important APIs/Data Structures
- Size helpers: `gfc_element_size` and `gfc_target_expr_size` compute scalar and aggregate storage requirements in target representation.
- Encoding APIs: `gfc_encode_character` and `gfc_target_encode_expr` serialize constants, arrays, substrings, and derived-type constructors to raw bytes.
- Decoding APIs: `gfc_interpret_integer`, `gfc_interpret_float`, `gfc_interpret_complex`, `gfc_interpret_logical`, `gfc_interpret_character`, `gfc_interpret_derived`, and `gfc_target_interpret_expr` rebuild `gfc_expr` constants from raw storage.
- Equivalence merge API: `gfc_merge_initializers` overlays bytewise initializers and detects conflicting overlaps.
- Conversion API: `gfc_convert_boz` reinterprets BOZ integer storage as `REAL`.
- Core data structures are `gfc_expr`, `gfc_typespec`, `gfc_constructor`, `gfc_component`, GMP/MPFR/MPC numeric containers, and GCC `tree` type nodes/backend declarations.

## Control Flow
- Size computation begins with small type-specific helpers (`size_integer`, `size_unsigned`, `size_float`, `size_complex`, `size_logical`, `size_character`). `gfc_element_size` switches on `e->ts.type`, derives scalar storage, and handles character lengths and derived/class sizes via backend type nodes. `gfc_target_expr_size` multiplies scalar size by array extent when rank is nonzero.
- Encoding starts in `gfc_target_encode_expr`. It first handles null input and arrays, then reuses `source->representation.string` if an existing target image is cached. Otherwise it dispatches by basic type to integer/float/complex/logical/character encoders or to `encode_derived` for structures. Substrings compute `[start,end]` bounds before character encoding.
- `encode_derived` walks the constructor list in lockstep with the derived type’s component list, uses backend field offsets (`DECL_FIELD_OFFSET` and `DECL_FIELD_BIT_OFFSET`) to place each component, zero-fills null components, and returns the full backend size of the derived type.
- Decoding mirrors encoding. `gfc_target_interpret_expr` dispatches by target type, falling into `interpret_array` for arrays and to `gfc_interpret_derived` for derived/class values. The routine also materializes `representation.string`, either by converting wide characters back to narrow storage or by copying the raw byte image into owned memory.
- `gfc_interpret_derived` has a special path for `iso_c_binding` pointer/funptr wrapper types, then otherwise rebuilds each component expression, reconstructs explicit-shape array component extents, computes component offsets from backend declarations, and recursively interprets nested storage.
- `expr_to_char` and `gfc_merge_initializers` provide recursive bytewise overlay for EQUIVALENCE-style initializers. Derived types are decomposed component-by-component; non-derived expressions are encoded into a temporary buffer and compared against `chk`/`data` to reject unequal overlapping writes.
- `gfc_convert_boz` picks the smallest integer kind able to hold the target bit width, encodes the BOZ integer into a buffer, clears the old integer payload, then reinterprets the bits as the requested real kind.

## Dependencies
- GCC middle-end/backend hooks: `tree.h`, `fold-const.h`, `stor-layout.h`, `native_encode_expr`, `native_interpret_expr`, `int_size_in_bytes`, `TREE_INT_CST_LOW`, `DECL_FIELD_OFFSET`, `DECL_FIELD_BIT_OFFSET`, and `ptr_type_node`.
- Fortran front-end semantic/trans helpers: `gfortran.h`, `trans.h`, `trans-const.h`, `trans-types.h`, `constructor.h`, and `target-memory.h`.
- Numeric conversion/runtime helpers: `arith.h`, GMP/MPFR/MPC conversion routines such as `gfc_conv_mpz_to_tree`, `gfc_conv_tree_to_mpz`, `gfc_conv_mpfr_to_tree`, and `gfc_conv_tree_to_mpfr`.
- Type/kind helpers: `gfc_get_int_type`, `gfc_get_unsigned_type`, `gfc_get_real_type`, `gfc_get_logical_type`, `gfc_get_char_type`, `gfc_typenode_for_spec`, `gfc_validate_kind`, `gfc_character_kinds`, and `gfc_integer_kinds`.

## Integration Points
- Constant folding and initializer lowering use this file to produce target-accurate byte images instead of host-layout approximations.
- `trans-common.cc` is an explicit consumer via `gfc_merge_initializers`, which merges overlapping equivalence initializers before building backend constructors.
- Derived-type constructor handling depends on backend field layout already being available on `gfc_component::backend_decl`.
- BOZ conversion is used by semantic/folding paths that need bit reinterpretation rather than arithmetic conversion.
- Cached `gfc_expr::representation` images allow other front-end stages to avoid re-encoding once a stable target representation exists.

## Risks
- Correctness depends on backend layout state. If field offsets or type nodes are unavailable or stale, derived-type encoding/decoding will produce wrong byte positions.
- Array-size and character-length handling assumes compile-time-constant shapes/lengths in key paths; nonconstant values make `gfc_target_expr_size` fail or force callers onto different paths.
- `gfc_convert_boz` currently asserts `ts->type == BT_REAL` despite the header comment mentioning REAL or COMPLEX, so callers must align with the implementation rather than the broader description.
- The code assumes component sizes are multiples of `BITS_PER_UNIT` and explicitly does not support bit-field-like packing.
- `expr_to_char` uses `alloca` for temporary buffers sized from target expressions, which is simple but can be risky for very large constant aggregates.

## Test/Build Signals
- The implementation is assertion-heavy (`gcc_assert`) around buffer sizing, layout assumptions, and special-case invariants, so checking builds are important.
- Includes from both the Fortran front end and GCC backend indicate this unit is exercised in compiler builds that perform constant folding, data initialization, and target layout.
- Useful regression areas include derived-type constants, explicit-shape component arrays, character kind conversions, equivalence overlap diagnostics, ISO C binding pointer wrappers, and BOZ-to-real reinterpretation.
- Because it serializes to target bytes, cross-target or ABI-sensitive tests are especially relevant; host-only tests may miss layout-dependent failures.
