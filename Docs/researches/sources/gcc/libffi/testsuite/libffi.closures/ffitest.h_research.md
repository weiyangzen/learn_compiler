# Research: sources/gcc/libffi/testsuite/libffi.closures/ffitest.h

## Purpose
The file is a libffi testsuite case centered on `ffitest.h`. It is a forwarding header used to share the common test harness between the call and closure subdirectories.

## Important APIs/data structures
The only declaration here is `#include "../libffi.call/ffitest.h"`, so the file acts as an alias for the shared test harness macros, ABI-selection helpers, and common type definitions used by closure tests.

## Control flow
There is no executable control flow in this file. Inclusion resolution is the entire behavior: the preprocessor redirects closure-side tests to the shared call-side harness header.

## Dependencies
Direct source dependencies are `../libffi.call/ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test.

## Integration points
The integration point is intentionally minimal: closure-side source files include this header name, and the preprocessor reroutes them to the canonical harness in `libffi.call`. That keeps both subtrees on one shared definition set for macros, ABI aliases, and helper declarations.

## Risks
The main risk is accidental undercoverage: each file isolates one ABI corner, so a regression outside the exact argument shape used here may still require a neighboring test to catch it.

## Test/build signals
No file-local DejaGnu directives are present beyond whatever the included harness contributes. The meaningful build signal for this forwarding header is simply that closure tests can include it without missing-symbol or missing-include failures.
