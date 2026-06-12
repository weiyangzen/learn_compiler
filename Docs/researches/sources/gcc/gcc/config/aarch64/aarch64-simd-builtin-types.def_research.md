# Research: sources/gcc/gcc/config/aarch64/aarch64-simd-builtin-types.def

## Purpose
This definition file enumerates the builtin AdvSIMD types that GCC exposes for AArch64 SIMD intrinsics, mapping user-facing type names onto machine modes and type modifiers.

## Important APIs/data structures
- Each line is an `ENTRY(name, mode, modifier, code)` declaration.
- The visible entries cover signed and unsigned integer vectors, polynomial scalar/vector types, floating-point vector types, bfloat16 vectors, and modal float8 vector types.
- Examples include `Int8x8_t -> V8QI`, `Float32x4_t -> V4SF`, `Poly128_t -> TI`, and `Mfloat8x16_t -> V16QI` with `modal_float`.

## Control flow
- No runtime behavior exists here; includers define `ENTRY` to generate enums, type tables, builtin signatures, or frontend-visible type descriptors.
- The fourth numeric field appears to be a category or encoding used by the generator framework rather than direct executable logic.

## Dependencies
- Depends on the include-site macro contract for `ENTRY`.
- Relies on machine modes defined in `aarch64-modes.def` and on the surrounding builtin/type generation machinery.

## Integration points
- Feeds the AArch64 intrinsic frontend/backend pipeline by providing the canonical type inventory used in builtin declarations.
- Connects directly to the much larger builtin-definition files that name operations over these types.

## Risks
- Type-name/mode mismatches would surface as wrong intrinsic signatures or codegen bugs.
- Because the file is declarative, generator misuse can silently affect many builtins at once.
- New modal types such as `Mfloat8*` need consistent support across type lowering, builtin gating, and instruction patterns.

## Test/build signals
- Intrinsic parsing and codegen tests are the main regression surface.
- Tight coupling to mode names means backend mode changes are likely to break this file quickly at compile time.
