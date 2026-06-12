# Research: sources/gcc/libffi/testsuite/libffi.go/ffitest.h

## Purpose
Local include shim that forwards Go tests to the common `libffi.call` harness while letting the Go testsuite keep short include paths and shared ABI/test macros.

## Important APIs/Data Structures
- `#include "../libffi.call/ffitest.h"`: the only operative line in the file.

## Control Flow
1. The preprocessor includes this file and is immediately redirected to the shared libffi call harness.

## Dependencies
- Depends entirely on `../libffi.call/ffitest.h`.
- Used by the Go-specific regression sources in this directory.

## Integration Points
- Keeps Go tests aligned with the same assertion macros and helper constants used elsewhere in libffi tests.
- Serves as the local compatibility layer for the Go testsuite subset.

## Risks
- Any incompatible change to the shared harness propagates straight into the Go tests.
- The file has no independent logic, so its only failure mode is include-path or harness mismatch.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `../libffi.call/ffitest.h`.
