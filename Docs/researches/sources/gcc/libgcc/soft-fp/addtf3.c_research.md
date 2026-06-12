# Research: sources/gcc/libgcc/soft-fp/addtf3.c

## Purpose
`addtf3.c` implements `__addtf3`, the libgcc software floating-point helper for quad-precision addition. Its role is to expose a `TFtype`-based ABI entry point and route the actual work through the common `soft-fp` quad-format macro pipeline.

## Important APIs/Data Structures
- `TFtype` is the exported quad-precision scalar type used by callers and the return value.
- `FP_DECL_EX` sets up floating-point exception tracking for the operation.
- `FP_DECL_Q(A)`, `FP_DECL_Q(B)`, and `FP_DECL_Q(R)` allocate internal quad-format operand/result objects.
- `FP_INIT_ROUNDMODE` captures the active rounding configuration before unpacking or arithmetic occurs.
- `FP_UNPACK_SEMIRAW_Q` converts each input `TFtype` into the internal semi-raw quad representation.
- `FP_ADD_Q` performs quad-precision addition using the shared `soft-fp` implementation strategy.
- `FP_PACK_SEMIRAW_Q` converts the internal result back into the external `TFtype`.
- `FP_HANDLE_EXCEPTIONS` finalizes exception side effects after the result has been packed.

## Control Flow
`__addtf3` follows the same wrapper template as the other add helpers:
1. Declare exception state and internal quad operands/results.
2. Initialize rounding-mode tracking.
3. Unpack input `a` into `A`.
4. Unpack input `b` into `B`.
5. Invoke `FP_ADD_Q(R, A, B)`.
6. Pack `R` into the local return object `r`.
7. Propagate any pending exception state.
8. Return `r`.

The function body is branch-free and loop-free. Format-specific behavior lives entirely in the `*_Q` macro expansions.

## Dependencies
- Direct includes: `soft-fp.h` and `quad.h`.
- The source relies on those headers to define `TFtype` plus the quad-precision declaration, unpack, add, repack, and exception macros.
- Any target-specific support for quad precision is therefore external to this file and must be supplied by the surrounding `soft-fp` configuration.

## Integration Points
- `__addtf3` is an ABI-level runtime helper for compiler-generated quad-precision addition sequences on targets that need software emulation.
- It is part of a family of near-identical wrappers (`__addsf3`, `__adddf3`, `__addtf3`) that normalize the interface between frontend code generation and the shared arithmetic core.
- The only hooks into broader runtime state are the `soft-fp` rounding-mode initialization and exception-delivery macros.

## Risks
- Quad precision commonly has the most target-specific support burden, so this wrapper is especially dependent on `quad.h` being correct for the active ABI and representation.
- Since the function is only glue, operational bugs will almost always reflect macro-layer errors, but they still surface through this symbol.
- The strict sequence of init, unpack, add, pack, and exception handling should be preserved; reordering would risk silently changing IEEE-visible behavior.

## Test/Build Signals
- Build success depends on `quad.h` exposing the quad-format `soft-fp` interface expected here; unsupported targets would fail at compile time rather than inside the function body.
- Consistency with the single- and double-precision wrappers is a maintenance signal that this file still matches the established `soft-fp` calling convention.
- Runtime validation should emphasize quad-precision edge cases: very large exponent gaps, NaN/infinity handling, subnormal normalization, signed zero, and exception signaling under alternate rounding modes.
