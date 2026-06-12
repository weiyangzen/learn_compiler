# Research: sources/gcc/gcc/config/riscv/riscv_crypto.h

## Purpose
This header publishes inline intrinsics for the RISC-V scalar crypto extensions. It exposes AES, SHA-2, SM3, and SM4 operations through GCC builtin wrappers and defines feature macros for the crypto subsets.

## Important APIs/Data Structures
- Feature macros: `__riscv_intrinsic_zknd`, `__riscv_intrinsic_zkne`, `__riscv_intrinsic_zknh`, `__riscv_intrinsic_zksed`, `__riscv_intrinsic_zksh`, plus synthesized `__riscv_intrinsic_zkn` and `__riscv_intrinsic_zks`.
- AES intrinsics: `__riscv_aes32dsi`, `__riscv_aes32dsmi`, `__riscv_aes64ds`, `__riscv_aes64dsm`, `__riscv_aes64im`, `__riscv_aes64ks1i`, `__riscv_aes64ks2`, `__riscv_aes32esi`, `__riscv_aes32esmi`, `__riscv_aes64es`, `__riscv_aes64esm`.
- Hash intrinsics: `__riscv_sha256*`, `__riscv_sha512*`, `__riscv_sm3p0`, `__riscv_sm3p1`.
- SM4 intrinsics: `__riscv_sm4ed`, `__riscv_sm4ks`.
- No custom structs exist; this file is a thin inline API layer over builtins.

## Control Flow
- Preprocessor guards expose each family only when the corresponding extension macro is active.
- `__riscv_xlen` selects RV32-only or RV64-only entry points.
- Some immediate-style intrinsics use `#ifdef __OPTIMIZE__` to choose between always-inline wrappers and direct macro aliases, avoiding non-optimized inline constraints for constant operands.
- All operational flow terminates in builtin calls; instruction selection happens later in builtin lowering.

## Dependencies
- Depends on RISC-V predefined feature macros and scalar-crypto builtin registration inside GCC.
- Shares macro-level composition logic with `riscv_bitmanip.h` because umbrella `zkn`/`zks` require both bitmanip and crypto subsets.
- Uses `stdint.h` only for fixed-width scalar types.

## Integration Points
- Included by user code that needs scalar crypto intrinsics.
- Serves as the public API boundary between frontend-visible intrinsic names and backend builtin lowering.
- Constant-immediate intrinsics such as `aes32*`, `aes64ks1i`, and `sm4*` rely on backend validation of immediate constraints.

## Risks
- Immediate-operand wrappers are easy to mis-specify; wrong `__OPTIMIZE__` handling or macro wrappers can change diagnostics and constant-folding behavior.
- Feature composition errors would misrepresent extension availability to user code.
- RV32/RV64 gating is sensitive because many operations exist only on one XLEN or differ in semantics.

## Test/Build Signals
- Compile tests should cover inclusion under different `-march` strings and verify missing-extension diagnostics.
- Backend codegen tests for scalar crypto instructions are the main signal that builtin names, immediate constraints, and instruction selection still align.
- Header-level failures appear quickly as missing builtins or duplicate/conflicting declarations.
