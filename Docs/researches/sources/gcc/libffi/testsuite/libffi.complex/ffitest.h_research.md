# Research: sources/gcc/libffi/testsuite/libffi.complex/ffitest.h

## Purpose
Forwards the complex tests to the shared `libffi.call` test harness header so all complex tests use the same `CHECK` macros, `MAX_ARGS`, ABI helpers, and utility definitions as the rest of the libffi testsuite.

## Important APIs/Data Structures
- `#include "../libffi.call/ffitest.h"`: the file is purely a local include shim.

## Control Flow
1. When a complex test includes `ffitest.h`, the preprocessor immediately redirects to the common libffi call harness header.

## Dependencies
- Depends entirely on `../libffi.call/ffitest.h`; there is no standalone logic here.
- Used by nearly every file in `libffi.complex` directly or indirectly through shared `.inc` bodies.

## Integration Points
- Keeps include paths short and consistent inside the `libffi.complex` directory.
- Ensures complex tests share the same assertion and helper macros as other libffi tests.

## Risks
- If the shared harness header changes incompatibly, every complex test inherits that change immediately.
- Because this file is just a forwarder, it cannot insulate the complex tests from upstream harness refactors.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `../libffi.call/ffitest.h`.
