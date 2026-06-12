# Research: sources/gcc/gcc/config/riscv/riscv_bitmanip.h

## Purpose
This public header exposes C/C++ inline intrinsics for the RISC-V bit-manipulation extensions. It maps user-facing intrinsic names onto GCC builtins for Zbb, Zbc, Zbkb, Zbkc, and Zbkx, while also synthesizing umbrella intrinsic feature macros such as `__riscv_intrinsic_zkn` and `__riscv_intrinsic_zks` when the prerequisite subsets are present.

## Important APIs/Data Structures
- Feature macros: `__riscv_intrinsic_zbb`, `__riscv_intrinsic_zbc`, `__riscv_intrinsic_zbkb`, `__riscv_intrinsic_zbkc`, `__riscv_intrinsic_zbkx`, plus conditional composite macros `__riscv_intrinsic_zkn` and `__riscv_intrinsic_zks`.
- Inline wrappers for bit-count and bit-rearrangement operations, including `__riscv_clz_*`, `__riscv_ctz_*`, `__riscv_cpop_*`, `__riscv_orc_b_*`, `__riscv_ror_*`, `__riscv_rol_*`, `__riscv_rev8_*`, `__riscv_brev8_*`, `__riscv_zip_32`, `__riscv_unzip_32`, `__riscv_clmul*`, and `__riscv_xperm*`.
- The main data dependency is `stdint.h`; no custom structs or classes are introduced.

## Control Flow
- The file is entirely preprocessor- and inline-wrapper driven.
- Extension guards such as `#if defined (__riscv_zbb)` or `#if defined (__riscv_zbkx)` control which intrinsic family becomes visible.
- XLEN-sensitive branches select 32-bit versus 64-bit overload sets.
- Each exposed intrinsic forwards directly to a builtin like `__builtin_riscv_clz_32` or `__builtin_riscv_xperm8`, so runtime control flow is owned by GCC builtin lowering rather than this header.

## Dependencies
- Requires backend support for the referenced builtins and predefined feature macros like `__riscv_zbb` and `__riscv_xlen`.
- Depends on the compiler's RISC-V builtin registration machinery, not on local helper code in this file.

## Integration Points
- User programs include this header to access scalar bitmanip intrinsics.
- GCC front ends and the backend agree on names through the builtin namespace; if builtin registration changes, this wrapper layer must stay synchronized.
- Composite crypto-related feature macros (`zkn`, `zks`) make this header coordinate with `riscv_crypto.h` at the macro level.

## Risks
- Wrapper/builtin name drift would break user source compatibility or cause compile failures.
- Incorrect extension guards would expose intrinsics on unsupported targets or hide them on valid ones.
- XLEN condition mistakes would produce wrong-width APIs or codegen mismatches on RV32 vs RV64.

## Test/Build Signals
- Build failures surface when builtin symbols are missing or signature mismatches occur.
- Effective coverage comes from RISC-V intrinsic tests that compile the header under different `-march` configurations and from execution/codegen tests validating builtin lowering for Zbb/Zbc/Zbk* instructions.
