# Research: sources/gcc/libgcc/soft-fp/addsf3.c

## Purpose
`addsf3.c` defines `__addsf3`, the software floating-point helper for single-precision addition. It provides the exported libgcc entry point that converts two `SFtype` values into the internal `soft-fp` representation, dispatches the shared single-format add logic, and returns the repacked result.

## Important APIs/Data Structures
- `SFtype` is the external single-precision operand/result type.
- `FP_DECL_EX` introduces the per-call exception bookkeeping used by the `soft-fp` framework.
- `FP_DECL_S(A)`, `FP_DECL_S(B)`, and `FP_DECL_S(R)` create internal single-precision state containers.
- `FP_INIT_ROUNDMODE` records the current rounding mode before arithmetic starts.
- `FP_UNPACK_SEMIRAW_S` converts each incoming `SFtype` into the internal semi-raw single-format object.
- `FP_ADD_S` performs the actual single-precision addition in macro form.
- `FP_PACK_SEMIRAW_S` translates the internal result back into the outward-facing `SFtype`.
- `FP_HANDLE_EXCEPTIONS` emits any pending floating-point exceptions after the result is prepared.

## Control Flow
The body is a linear adapter:
1. Allocate exception state and internal operand/result objects.
2. Initialize rounding-mode state.
3. Unpack `a` into `A`.
4. Unpack `b` into `B`.
5. Compute `R = A + B` with `FP_ADD_S`.
6. Pack `R` into local variable `r`.
7. Commit exception side effects.
8. Return `r`.

Like `adddf3.c`, this source contains no local conditional control flow. All special handling for normalization, NaNs, infinities, sticky bits, and rounding is hidden behind the macro layer.

## Dependencies
- Direct includes: `soft-fp.h` and `single.h`.
- The function depends on the single-precision macro family supplied by those headers for operand declaration, unpacking, arithmetic, repacking, and exception handling.
- Correctness is therefore coupled tightly to the target configuration of the `soft-fp` subsystem rather than to logic written in this translation unit.

## Integration Points
- `__addsf3` is intended as a compiler/runtime support symbol for single-precision addition when libgcc must emulate the operation in software.
- It mirrors the same structure used by the double- and quad-precision helpers, which lets code generation choose precision-specific entry points while reusing the same internal framework.
- The function integrates with the process floating-point environment only indirectly through `FP_INIT_ROUNDMODE` and `FP_HANDLE_EXCEPTIONS`.

## Risks
- The source is mechanically simple, so regressions are more likely to come from the included macro definitions than from this file itself.
- Since all semantics are hidden in macros, debugging failures from this entry point can be non-obvious: line-level tracing in this file reveals little about the actual arithmetic path.
- The wrapper assumes the single-format macro family remains API-compatible with this call sequence; header contract drift would break the function immediately.

## Test/Build Signals
- The file should compile whenever `soft-fp` single-precision support is enabled and `single.h` provides the expected declarations/macros.
- Structural consistency with `adddf3.c` and `addtf3.c` is a useful maintenance signal: differences beyond type/macro suffixes would deserve scrutiny.
- High-value runtime coverage would include corner cases around subnormals, NaN propagation, signed zero results, and rounding/exception behavior across multiple host rounding modes.
