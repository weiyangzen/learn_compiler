# Research: sources/gcc/libdecnumber/decContext.h

## Purpose
`decContext.h` defines the shared execution context for the decNumber decimal arithmetic library. It centralizes precision, exponent range, rounding, trap handling, and sticky status flags so arithmetic and conversion routines can apply IEEE-style decimal behavior consistently across fixed-size and variable-size decimal formats.

## Important APIs/Data Structures
`decContext` is the core structure. Its fields are `digits`, `emax`, `emin`, `round`, `traps`, `status`, and `clamp`, with optional `extended` when `DECSUBSET` is enabled. The `enum rounding` values encode all supported rounding modes, with `DEC_ROUND_HALF_EVEN` as the default. The header also defines `enum decClass` for value classification, flag constants such as `DEC_Division_by_zero`, `DEC_Invalid_operation`, `DEC_Overflow`, and grouped masks such as `DEC_Errors`, `DEC_NaNs`, and `DEC_Information`.

The exported API covers context lifecycle and status management: `decContextDefault`, `decContextSetRounding`, `decContextGetRounding`, `decContextSetStatus`, `decContextSetStatusQuiet`, `decContextClearStatus`, `decContextZeroStatus`, `decContextSaveStatus`, `decContextRestoreStatus`, `decContextTestStatus`, `decContextTestSavedStatus`, `decContextStatusToString`, and `decContextSetStatusFromString` variants. `decContextTestEndian` is a low-level utility for byte-order checks.

## Control Flow
This is a contract header, so its main flow is declarative rather than algorithmic. Compile-time flow is important:

- `DECEXTFLAG` switches between extended status-bit assignments and a reduced IEEE-only mapping.
- `DECSUBSET` conditionally adds the `extended` field and the `DEC_Lost_digits` flag path.
- `decContextSymbols.h` is included before declarations so symbol renaming can happen under `IN_LIBGCC2`.
- C++ linkage wrappers gate the public function declarations.

At runtime, the intended flow is that callers initialize a `decContext`, pass it into operations, and then inspect or mutate `status`, `traps`, and `round` via the helper APIs.

## Dependencies
Direct dependencies are `gstdint.h` for fixed-width integer types, `<stdio.h>` for I/O-related declarations used by implementations, `<signal.h>` for trap support, and `decContextSymbols.h` for alternate exported symbol names. The type and macro surface here is designed to be consumed by other decimal modules, including fixed-size decimal formats and generic `decNumber` code.

## Integration Points
Every arithmetic module that needs rounding rules, exponent limits, or exception propagation integrates through `decContext`. The status flag definitions are also a cross-file contract with exception support layers such as `decExcept.h` and any code that maps decimal exceptions onto host floating-point environments. The initialization descriptors (`DEC_INIT_DECIMAL32`, `DEC_INIT_DECIMAL64`, `DEC_INIT_DECIMAL128`) tie this header to fixed-size IEEE decimal formats.

## Risks
The file comments explicitly require all context fields to remain valid, so misuse can produce undefined library behavior. The `DECEXTFLAG` and `DECSUBSET` compile-time switches change structure layout and flag semantics, which is a portability risk if different objects in the same build use inconsistent settings. The top byte of the status word is reserved for internal use, so external code that treats `status` as fully application-owned could conflict with library assumptions.

## Test/Build Signals
The header contains strong invariants in comments for valid field ranges and legal status bits, which function as build-time and review-time contracts. The presence of `decContextTestEndian` suggests portability validation is expected during integration. There are no direct tests in this file, but the dense set of exported status helpers indicates this header is intended to be exercised indirectly by arithmetic and conversion tests across the decimal library.
