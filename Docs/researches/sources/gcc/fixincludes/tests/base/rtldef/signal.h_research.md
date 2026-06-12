# Research: sources/gcc/fixincludes/tests/base/rtldef/signal.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `signal.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/rtldef/signal.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- The interesting public surface is the preprocessor gating itself: `VMS_ADD_MISSING_BRACES_CHECK`.

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Beyond the repair checks, there are few internal decision points; most content is emitted linearly once its block is selected.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/rtldef/signal.h` plus the `fixincludes` rule that rewrites it.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `VMS_ADD_MISSING_BRACES_CHECK`.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.
- These declarations sit on low-level ABI boundaries, so even small signature or macro mismatches can break runtime behavior across libc, kernel, or threading layers.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/rtldef/signal.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `VMS_ADD_MISSING_BRACES_CHECK`.
