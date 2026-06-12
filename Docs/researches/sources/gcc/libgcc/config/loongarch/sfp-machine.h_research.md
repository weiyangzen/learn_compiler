# Research: sources/gcc/libgcc/config/loongarch/sfp-machine.h

## Purpose
This header is the LoongArch machine-description layer for GCC's generic soft-fp runtime. It chooses limb sizes, multiplication and division kernels, comparison result type, NaN policy, and floating-point exception plumbing for both soft-float and hard-float configurations.

## Important APIs/Data Structures
- The file selects either 64-bit or 32-bit `_FP_W_TYPE` configuration based on `__loongarch64` and defines `TItype`/`UTItype` for 128-bit arithmetic on the 64-bit side.
- Kernel-selection macros `_FP_MUL_MEAT_*` and `_FP_DIV_MEAT_*` bind soft-fp operations to one-, two-, or four-word generic implementations.
- `CMPtype` is mapped to the GCC target mode `__libgcc_cmp_return__` so soft-fp comparisons match compiler expectations.
- Under `__loongarch_hard_float`, macros such as `FP_INIT_ROUNDMODE`, `FP_ROUNDMODE`, `FP_TRAPPING_EXCEPTIONS`, and `FP_HANDLE_EXCEPTIONS` integrate soft-fp operations with the hardware FCSR.

## Control Flow
- There is no direct runtime code in the header, but its macro choices control how the generic soft-fp templates expand for LoongArch.
- On hard-float builds, generated routines snapshot FCSR, derive the current round mode and trap mask, then write back sticky and cause bits after the operation.
- NaN propagation is simplified by `_FP_CHOOSENAN`, which always copies operand `X` and marks the result as NaN.

## Dependencies
- The file depends on the generic soft-fp headers and helper macros, plus LoongArch builtins for moving values to and from FCSR.
- It assumes little-endian layout and advertises `_FP_TININESS_AFTER_ROUNDING 1` as part of the target's IEEE behavior selection.

## Integration Points
- Every soft-float libgcc routine generated for LoongArch includes this header to obtain target-specific arithmetic policy.
- The hard-float exception macros let generic soft-fp code interoperate with the hardware status register instead of keeping exceptions purely software-local.

## Risks
- The NaN-choice rule always preferring `X` is simple but target-policy-sensitive; changing compiler expectations here would affect every soft-fp NaN result.
- The header has two substantially different configurations for 32-bit and 64-bit LoongArch, so coverage must include both word-size families.

## Test/Build Signals
- The file's health is signaled indirectly by successful compilation and execution of LoongArch soft-fp arithmetic, comparison, NaN, and exception tests.
- Hard-float testing should verify that FCSR exception bits and rounding behavior match hardware expectations after libgcc soft-fp helper calls.
