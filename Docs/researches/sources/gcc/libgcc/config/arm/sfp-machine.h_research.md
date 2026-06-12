# Research: sources/gcc/libgcc/config/arm/sfp-machine.h

## Purpose
This header configures GNU soft-fp machinery for ARM. It defines word sizes, NaN conventions, exception/rounding hooks, endian behavior, alias helpers, and EABI symbol renames used by software floating-point implementations.

## Important APIs/data structures
- Core soft-fp type configuration: `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`.
- Comparison type: `__gcc_CMPtype` / `CMPtype`.
- Exception hooks under `__ARM_FP`: `FP_EX_*`, `FP_HANDLE_EXCEPTIONS`, `FP_INIT_ROUNDMODE`, `FP_ROUNDMODE`, `_FP_DECL_EX`.
- Rounding-mode constants: `FP_RND_NEAREST`, `FP_RND_PINF`, `FP_RND_MINF`, `FP_RND_ZERO`, `FP_RND_MASK`.
- Arithmetic backend selectors: `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`.
- NaN policy macros: `_FP_NANFRAC_*`, `_FP_NANSIGN_*`, `_FP_CHOOSENAN`, `_FP_KEEPNANFRACP`, `_FP_QNANNEGATEDP`.
- ABI rename section mapping generic libgcc soft-float names to ARM EABI names.

## Control flow
- As a header, it contributes compile-time control flow rather than runtime logic.
- When `__ARM_FP` is set, soft-fp operations capture FPSCR rounding mode with `__builtin_arm_get_fpscr()` and forward accumulated exception bits to `__sfp_handle_exceptions`.
- EABI renaming macros rewrite generic helper names like `__addsf3` or `__fixdfsi` to `__aeabi_*` names during compilation of soft-fp sources.
- `_FP_CHOOSENAN` defines how signaling/quiet NaN selection prefers operands when combining NaNs.

## Dependencies
- Depends on GNU soft-fp infrastructure headers/macros that consume these definitions.
- Uses ARM builtin `__builtin_arm_get_fpscr`.
- References `__sfp_handle_exceptions`, implemented in `sfp-exceptions.c`.

## Integration points
- Included by ARM soft-fp sources to specialize generic soft-fp code for ARM ABI and hardware behavior.
- EABI renames align soft-fp-generated symbols with the external ABI consumed by compiler-emitted calls.
- Exception and rounding hooks integrate software math with hardware FPSCR state when an FPU exists.

## Risks
- This header encodes ABI-visible symbol-name remapping; incorrect edits can create duplicate or missing symbols at link time.
- NaN and rounding policy macros affect numerical semantics across all soft-fp operations.
- Endianness macros must stay consistent with the target configuration or bitfield assembly in soft-fp code will break.

## Test/build signals
- Presence of both generic soft-fp configuration macros and ARM EABI renames shows this header sits on the boundary between reusable soft-fp code and ARM ABI policy.
- The `__ARM_FP` conditional path is a build signal that both pure software and mixed hardware/software configurations are supported.
