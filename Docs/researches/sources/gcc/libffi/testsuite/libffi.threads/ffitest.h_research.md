# Research: sources/gcc/libffi/testsuite/libffi.threads/ffitest.h

## Purpose
Forwarding header that reuses the common `libffi.call` harness for the thread-safety tests, avoiding a duplicate local harness definition.

## Important APIs/Data Structures
- `#include "../libffi.call/ffitest.h"`: sole content of the file.

## Control Flow
1. Inclusion is immediately redirected to the shared call-test harness header.

## Dependencies
- Depends on `../libffi.call/ffitest.h`.
- Used by thread-related tests in `libffi.threads`.

## Integration Points
- Keeps thread tests aligned with the standard libffi test macros and helper constants.
- Provides a stable local include name inside the thread test directory.

## Risks
- Any harness-level macro change reaches the thread tests immediately.
- There is no standalone logic here to adapt or filter shared harness behavior.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `../libffi.call/ffitest.h`.
