# Research: sources/gcc/gcc/m2/pge-boot/Gtermios.h

## Purpose
Defines the C-facing bootstrap ABI for the Modula-2 `termios` wrapper. The header gives generated or hand-written Modula-2 runtime code an opaque handle type and a stable set of procedures independent of host `termios` layout details.

## Important APIs/data structures
- `termios_TERMIOS`: opaque `void *` handle for a host `struct termios`.
- `termios_ControlChar`: exported enum for control characters like `vintr`, `veof`, and `veol2`.
- `termios_Flag`: exported enum covering input flags, output flags, baud rates, character sizes, and local flags.
- Function declarations for object lifecycle, baud helpers, attribute getters/setters, raw-mode conversion, flow-control helpers, and enum-based `GetFlag`/`SetFlag`/`GetChar`/`SetChar`.

## Control flow
- This file has no runtime control flow.
- Preprocessor logic defines `EXTERN` differently depending on `_termios_C`, allowing one translation unit to provide definitions while others import them.

## Dependencies
- Includes `<stdbool.h>` and `GSYSTEM.h`.
- Uses the `PROC` support typedef block if `PROC_D` has not already been defined.

## Integration points
- `Gtermios.cc` is the implementation and must preserve enum ordering and signatures.
- Modula-2 generated bootstrap code can include this header to call the C bridge directly.
- The opaque pointer design isolates consumers from host `termios` representation.

## Risks
- The interface is generated and dense; accidental edits can desynchronize it from `Gtermios.cc`.
- Exported enum values encode ABI. Reordering entries would break callers without any compile-time indication.
- The header advertises host-dependent capabilities uniformly, but actual support is decided at runtime through `false` returns in the implementation.

## Test/build signals
- Successful inclusion from C and C++ is a key signal because the header wraps declarations in `extern "C"`.
- Build correctness depends on matching generated consumers and `Gtermios.cc` definitions exactly.
