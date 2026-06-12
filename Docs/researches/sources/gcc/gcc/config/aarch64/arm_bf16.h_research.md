# Research: sources/gcc/gcc/config/aarch64/arm_bf16.h

## Purpose
This header provides the scalar AArch64 BF16 ACLE interface for GCC. Its job is narrow: define the public BF16 scalar typedefs and expose conversion helpers between `float` and `bfloat16_t` using AArch64 BF16 builtins.

## Important APIs/Data Structures
The public type aliases are the main data surface:

- `typedef __bf16 bfloat16_t;`
- `typedef float float32_t;`

The functional API consists of two always-inline wrappers inside a `#pragma GCC target ("+nothing+bf16+nosimd")` region:

- `vcvth_bf16_f32(float32_t)` converts a 32-bit float to BF16 via `__builtin_aarch64_bfcvtbf`.
- `vcvtah_f32_bf16(bfloat16_t)` converts BF16 back to 32-bit float via `__builtin_aarch64_bfcvtsf`.

There are no structs, enums, or helper macros beyond the include guard and pragma scaffolding.

## Control Flow
Control flow is minimal. Each intrinsic is a direct inline forwarder to a single builtin and has no branching or local state.

The only meaningful control dimension is compile-time feature selection. `#pragma GCC push_options` and `#pragma GCC target ("+nothing+bf16+nosimd")` force these wrappers to compile with BF16 enabled while explicitly disabling SIMD assumptions for this header block. `#pragma GCC pop_options` then restores the caller's previous option state.

## Dependencies
The header depends on GCC support for the scalar BF16 type `__bf16` and for the AArch64 conversion builtins `__builtin_aarch64_bfcvtbf` and `__builtin_aarch64_bfcvtsf`.

It also depends on GCC honoring per-header target pragmas so that the wrappers are tied to the BF16 extension regardless of the including translation unit's broader options.

Because the file defines ACLE names rather than implementing conversions manually, it is tightly coupled to backend builtin definitions and type lowering.

## Integration Points
This is a public compiler header consumed by user code that wants BF16 scalar conversions without writing inline assembly or backend-specific builtins directly.

It integrates upward with the ACLE source interface and downward with GCC's AArch64 builtin expander. The typedefs also provide the user-visible BF16 scalar type naming expected by Arm-oriented source code.

The file is also conceptually aligned with the broader AArch64 feature model, since BF16 availability in user code needs to match backend feature gating and codegen support.

## Risks
The interface is small but ABI- and type-sensitive. Any change to the exposed typedefs would affect user source compatibility immediately.

The target pragma is important. If `+bf16` were omitted or `+nosimd` behavior changed unintentionally, code using the header could either fail to compile or compile under different feature assumptions than intended.

Because the conversions are builtin-backed, incorrect builtin selection would not be obvious from the header itself but would produce wrong instruction selection or semantic mismatches in generated code.

## Test/Build Signals
Build signals are straightforward: the header should compile cleanly when included in AArch64-targeted C/C++ source, and both functions should inline successfully.

Relevant regression tests would verify that:

- `bfloat16_t` is accepted as a user-visible scalar type.
- Each wrapper lowers to the correct BF16 conversion builtin/instruction.
- Compilation behavior reflects BF16 enablement from the pragma block rather than requiring the user to hand-enable the extension around every include.
