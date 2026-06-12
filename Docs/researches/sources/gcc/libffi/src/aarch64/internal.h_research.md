# Research: sources/gcc/libffi/src/aarch64/internal.h

## Purpose
This header defines the private flag encoding and trampoline geometry shared by the AArch64 C and assembly backends. It is the compact ABI language used to describe return-value shapes, variadic state, register counts, and static trampoline layout.

## Important APIs/Data Structures
Important constants include the `AARCH64_RET_*` family, `AARCH64_RET_MASK`, `AARCH64_RET_IN_MEM`, `AARCH64_RET_NEED_COPY`, `AARCH64_FLAG_ARG_V`, `AARCH64_FLAG_VARARG`, `N_X_ARG_REG`, `N_V_ARG_REG`, and `CALL_CONTEXT_SIZE`. When static trampolines are enabled it also defines `AARCH64_TRAMP_MAP_SHIFT`, `AARCH64_TRAMP_MAP_SIZE`, and `AARCH64_TRAMP_SIZE`. Under `LIBFFI_ASM` it defines pointer-auth and branch-target-identification helper macros like `SIGN_LR`, `AUTH_LR_AND_RET`, and `BRANCH_AND_LINK_TO_REG`.

## Control Flow
There is no runtime logic, but there is a substantial preprocessor decision tree. The header first encodes return-type IDs, then shared argument-register geometry, then optional static trampoline sizing, and finally architecture-specific assembly helpers for Apple arm64e, Linux PAC-enabled systems, or plain non-PAC AArch64.

## Dependencies
It depends on configure-time feature macros such as `FFI_EXEC_STATIC_TRAMP`, `HAVE_ARM64E_PTRAUTH`, and `__ARM_FEATURE_PAC_DEFAULT`. It is consumed directly by `src/aarch64/ffi.c`, `src/aarch64/sysv.S`, and `src/aarch64/win64_armasm.S`.

## Integration Points
The flag values here are written by `ffi_prep_cif_machdep` in C and decoded by the assembly return dispatch tables. The PAC/BTI macros also determine how assembly emits unwind-safe authenticated prologues and branches.

## Risks
This file is a single point of truth for bit layouts and trampoline sizes, so even a one-bit mismatch can corrupt return handling or closure entry. The pointer-auth macro layer is particularly delicate because unwind metadata, signing modifiers, and branch forms all have to stay synchronized with the actual ABI.

## Test/Build Signals
Assembly and C must compile against the same constant set, so backend build success across Apple, Linux, and Windows AArch64 is the first signal. Runtime signals are correct result decoding for every `AARCH64_RET_*` case and working closures when PAC/BTI or static trampolines are enabled.
