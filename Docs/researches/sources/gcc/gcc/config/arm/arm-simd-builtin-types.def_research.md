# Research: sources/gcc/gcc/config/arm/arm-simd-builtin-types.def

## Purpose
This file is the X-macro table for ARM AdvSIMD builtin vector types. It enumerates the canonical SIMD type inventory, including type name, machine mode, signedness flavor, vector width, element-kind name, and a final numeric classification field used by consumers.

## Important APIs/Data Structures
- Every line is an `ENTRY(...)` macro invocation.
- Covered type families:
  - signed integer vectors: `Int8x8_t` through `Int64x2_t`
  - unsigned integer vectors: `Uint8x8_t` through `Uint64x2_t`
  - polynomial vectors: `Poly8x8_t`, `Poly16x4_t`, `Poly8x16_t`, `Poly16x8_t`
  - floating vectors: `Float16x4_t`, `Float32x2_t`, `Float16x8_t`, `Float32x4_t`
  - bfloat16 vectors: `Bfloat16x2_t`, `Bfloat16x4_t`, `Bfloat16x8_t`
- The table records both 64-bit and 128-bit vector forms, which lets consumers distinguish short vectors from full 128-bit ABI vectors.

## Control Flow
- There is no runtime control flow in the file itself.
- Consumers include it with an `ENTRY` macro that turns the inventory into concrete enums, tables, or declarations.
- Within the listed subset, `arm-mve-builtins.cc` depends on the consumer-generated `arm_simd_types` table and scans it in `arm_mve_type_for_scalar_type()` to find 128-bit ABI vector types for MVE element types.

## Dependencies
- Requires an `ENTRY` macro definition from the includer.
- Encodes machine modes like `V8QI`, `V16QI`, `V8HF`, `V8BF`, so consumers must understand GCC mode naming.
- The final numeric field’s semantics are not described in this file, so correct interpretation depends on external consumer code.

## Integration Points
- Shared type inventory for ARM SIMD support, not just MVE.
- Directly relevant to MVE because MVE builtin type registration reuses the AdvSIMD type catalog to obtain the canonical 16-byte vector ABI type for a scalar element type.
- Acts as a bridge between target-independent scalar type notions such as `int8`/`float32` and target-specific machine modes and vector widths.

## Risks
- Ordering and field-position stability matter because `.def` consumers often index tables by expansion order.
- If a 128-bit entry is removed or misdescribed, `arm_mve_type_for_scalar_type()` in `arm-mve-builtins.cc` can stop finding a matching ABI vector type and hit `gcc_unreachable()`.
- The undocumented final numeric field is a maintenance risk because its meaning is consumer-defined and not self-evident here.
- Adding new types without checking all includers can break assumptions about width coverage, signedness coverage, or mode uniqueness.

## Test/Build Signals
- Successful regeneration or compilation of consumers that expand `ENTRY(...)` is the primary build signal.
- The presence of both 64-bit and 128-bit forms across most families is a structural signal that this file supports multiple ARM SIMD frontends and lowering paths, including the MVE type-registration logic that specifically wants 128-bit matches.
- For the listed subset, the strongest behavioral signal is whether MVE type registration can still map scalar element types onto valid ABI vector types without assertion failures.
