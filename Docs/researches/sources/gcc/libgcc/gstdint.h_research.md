# Research: sources/gcc/libgcc/gstdint.h

## Purpose
`gstdint.h` is a tiny compatibility header used when libdecnumber is built as part of libgcc. It ensures the decimal-number code sees standard integer typedefs without relying on host-side decnumber configuration tricks.

## Important APIs/data structures
- Sole action: `#include <stdint.h>`.
- The comment documents that this is specifically for libdecnumber inside libgcc and that supported decimal-float targets already provide `<stdint.h>`.

## Control flow
- No runtime behavior exists.
- Preprocessor inclusion simply forwards standard fixed-width integer types into the libgcc/libdecnumber build.

## Dependencies
- Requires a system `<stdint.h>`.
- Assumes the target set that enables decimal floating point already has that header available.

## Integration points
- Used by libdecnumber-in-libgcc builds as a local replacement for broader host-header logic.
- Helps keep decimal floating-point support self-contained inside libgcc.

## Risks
- The file is intentionally minimal, so any target lacking `<stdint.h>` would fail immediately.
- Its correctness depends more on build-system assumptions than on code inside the file.

## Test/build signals
- The build signal is simple: decimal-float-related sources including this header compile successfully.
- Failures would appear as missing `<stdint.h>` or incompatible fixed-width integer definitions in the surrounding decnumber build.
- There is no direct runtime signal because the file has no executable content.
