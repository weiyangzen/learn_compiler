# Research: sources/gcc/libgcc/config/pa/sfp-machine.h

## Purpose
This header parameterizes GCC soft-fp for PA-RISC, defining word sizes, NaN selection, rounding/exception encodings, endian assumptions, and how soft-fp exception bits are turned into real PA hardware exceptions.

## Important APIs/Data Structures
- Type/width configuration: `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`, and on LP64 `TItype`/`UTItype`.
- Arithmetic backend selectors: `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`.
- NaN encoding and policy macros: `_FP_NANFRAC_*`, `_FP_NANSIGN_*`, `_FP_KEEPNANFRACP`, `_FP_QNANNEGATEDP`, `_FP_CHOOSENAN`.
- Rounding and exception constants: `FP_RND_*`, `FP_EX_*`, `FP_EX_SHIFT`, `FP_EX_ALL`.
- Control-word helpers: `_FPU_GETCW`, `FP_INIT_ROUNDMODE`, `FP_ROUNDMODE`, `FP_TRAPPING_EXCEPTIONS`.
- `FP_HANDLE_EXCEPTIONS` delegates to `__sfp_handle_exceptions`.

## Control Flow
- Compile-time branches select 32-bit vs 64-bit soft-fp word geometry.
- `_FPU_GETCW` snapshots PA floating-point state by storing/loading `%fr0` through memory, then extracts the low status halfword.
- `FP_INIT_ROUNDMODE` captures the current control word before operations.
- `FP_HANDLE_EXCEPTIONS` checks `_fex` and calls `__sfp_handle_exceptions` only when something was raised.
- `_FP_CHOOSENAN` chooses either a canonical NaN or propagates operand X depending on whether any operand was signaling.

## Dependencies
- Depends on generic soft-fp macros from the wider soft-fp framework.
- Declares external `__sfp_handle_exceptions`.
- Assumes PA is big-endian via `__BYTE_ORDER __BIG_ENDIAN`.

## Integration Points
- Included by PA soft-fp implementation files in libgcc.
- Couples soft-fp’s abstract arithmetic core to PA runtime semantics for rounding and traps.
- Strong alias helper macro is used by surrounding soft-fp code generation.

## Risks
- Status-word extraction is architecture-specific and non-obvious; changes can desynchronize soft-fp from hardware rounding mode.
- NaN propagation policy is target-defined here and affects observable IEEE behavior.
- Endianness and word-size assumptions are baked into layout-sensitive soft-fp code.

## Test/Build Signals
- Correctness signals include soft-fp arithmetic tests under different rounding modes, NaN propagation cases, and exception-delivery tests.
- The explicit callout to `__sfp_handle_exceptions` indicates EH/trap behavior is part of the contract, not an optional side effect.
