# Research: sources/gcc/libgcc/soft-fp/adddf3.c

## Purpose
`adddf3.c` defines `__adddf3`, the libgcc software floating-point entry point for double-precision addition. Its job is not to implement arithmetic directly in C operators; instead it adapts two `DFtype` inputs into the shared `soft-fp` macro machinery, invokes the generic double-format add path, and returns a packed `DFtype` result.

## Important APIs/Data Structures
- `DFtype` is the externally visible double-precision scalar type accepted and returned by `__adddf3`.
- `FP_DECL_EX` declares the exception-tracking state used by the `soft-fp` framework during the operation.
- `FP_DECL_D(A)`, `FP_DECL_D(B)`, and `FP_DECL_D(R)` allocate the internal double-format working objects for the left operand, right operand, and result.
- `FP_INIT_ROUNDMODE` captures the current rounding mode before any unpack/add/pack work begins.
- `FP_UNPACK_SEMIRAW_D` and `FP_PACK_SEMIRAW_D` convert between the external `DFtype` representation and the internal semi-raw double representation used by the macros.
- `FP_ADD_D` is the central arithmetic hook. In this file it is the only step that actually performs addition semantics.
- `FP_HANDLE_EXCEPTIONS` publishes any accumulated floating-point exception state after packing the result.

## Control Flow
The function follows a straight-line wrapper pattern:
1. Declare exception state and three internal double-precision working values.
2. Snapshot the active rounding mode.
3. Unpack input `a` into internal object `A`.
4. Unpack input `b` into internal object `B`.
5. Call `FP_ADD_D(R, A, B)` to compute the internal result.
6. Pack `R` back into the external `DFtype` local `r`.
7. Flush any pending exception flags through `FP_HANDLE_EXCEPTIONS`.
8. Return `r`.

There are no local branches, loops, or special-case checks in this file; all behavioral variation is delegated to the `soft-fp` macros.

## Dependencies
- Direct includes: `soft-fp.h` and `double.h`.
- The file depends completely on macro contracts from those headers for storage layout, operand decoding, rounding behavior, arithmetic, repacking, and exception propagation.
- The implementation assumes the target build provides a usable `DFtype` and the double-format macro family (`*_D`).

## Integration Points
- `__adddf3` is a runtime helper symbol that compiler-generated code can call when hardware double addition is unavailable, undesirable, or routed through libgcc software emulation.
- The wrapper participates in the larger `soft-fp` convention shared by sibling helpers such as single- and quad-precision add routines, which makes format-specific entry points uniform.
- Its exception and rounding behavior integrate with the global floating-point environment only through the macros, not through local logic.

## Risks
- Because the file is only a wrapper, most correctness risk is concentrated in macro expansion from `soft-fp.h` and `double.h`; this file would inherit those defects unchanged.
- The semi-raw unpack/pack path means subtle ABI or representation mismatches in `DFtype` handling would surface here even though the function body appears trivial.
- Any change to the wrapper order would be risky: initialization must precede unpacking, packing must occur before exception handling, and exception handling must happen before returning.

## Test/Build Signals
- The implementation is extremely small and should compile cleanly as long as the `soft-fp` double support headers are configured for the target.
- A useful validation signal is symmetry with the adjacent `addsf3.c` and `addtf3.c` wrappers: the same pipeline appears with only the precision-specific macro family changed.
- Runtime signals worth checking are IEEE-sensitive cases delegated through the macros: NaNs, infinities, denormals, signed zero behavior, rounding-mode changes, and exception flag delivery.
