# Research: sources/gcc/libdecnumber/decExcept.h

## Purpose
`decExcept.h` is the public declaration and macro-control header for temporary decimal floating-point exception support. It standardizes how the decimal runtime signals and tests exception flags in environments where full host exception plumbing is not being used.

## Important APIs/Data Structures
The header defines two build-time macros: `DFP_EXCEPTIONS_ENABLED` set to `1`, and `DFP_HANDLE_EXCEPTIONS(A)` mapped to `__dfp_raise_except(A)`. It declares the helper functions `__dfp_clear_except`, `__dfp_test_except`, and `__dfp_raise_except`.

There are no custom structs or enums in this file. The notable API design point is that the interface is intentionally small and flag-oriented.

## Control Flow
The control flow is declarative and macro-driven:

- Inclusion of `<fenv.h>` signals alignment with floating-point exception concepts even though the runtime implementation is simplified.
- `DFP_EXCEPTIONS_ENABLED` allows consumers to branch at compile time on exception support availability.
- `DFP_HANDLE_EXCEPTIONS(A)` centralizes the act of raising exception flags so call sites do not hardcode the helper function name.

At runtime, consumers are expected to call the declared helpers or rely on the macro wrapper.

## Dependencies
Direct dependencies are `<fenv.h>`, `dconfig.h`, and `decContext.h`. The header uses `decContext.h` to stay in the same decimal exception/condition ecosystem as the rest of libdecnumber, even though it does not expose `decContext` directly in its own function signatures.

## Integration Points
This header links arithmetic or conversion code that wants to surface decimal exceptions with the simplified backing implementation in `decExcept.c`. Because it exports a macro wrapper instead of only raw functions, it also acts as a normalization point for call sites throughout the decimal runtime support layer.

## Risks
The “temporary library support” framing and tiny API surface make it clear this is not a complete exception subsystem. Consumers may overinterpret `DFP_EXCEPTIONS_ENABLED` as meaning real hardware or `fenv` integration exists, when in practice the corresponding implementation is only a dummy sticky-flag store. The macro wrapper also hardwires the handling strategy at compile time.

## Test/Build Signals
The header’s biggest signal is that exception support is intentionally enabled but abstracted through macros, which simplifies swapping or stubbing implementations in builds. There are no tests here, but any validation should check that callers using `DFP_HANDLE_EXCEPTIONS` bind to the expected helper implementation and that the header compiles cleanly anywhere `<fenv.h>` is available.
