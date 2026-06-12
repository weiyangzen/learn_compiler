# Research: sources/cmake/Utilities/cmexpat/lib/internal.h

## Purpose
This private header centralizes internal Expat portability macros, formatting helpers, security-related defaults, and testing-only declarations. It is not part of the public API; instead it standardizes how the Expat implementation units talk to each other across compilers and build modes.

## Important APIs/data structures
- Calling-convention and inlining macros:
  - `FASTCALL`
  - `PTRCALL`
  - `PTRFASTCALL`
  - fallback `inline` handling
- Formatting helpers for platform-correct `printf` specifiers:
  - `EXPAT_FMT_ULL`
  - `EXPAT_FMT_PTRDIFF_T`
  - `EXPAT_FMT_SIZE_T`
- Utility macro:
  - `UNUSED_P`
- Security and allocation defaults:
  - `EXPAT_BILLION_LAUGHS_ATTACK_PROTECTION_MAXIMUM_AMPLIFICATION_DEFAULT`
  - `EXPAT_BILLION_LAUGHS_ATTACK_PROTECTION_ACTIVATION_THRESHOLD_DEFAULT`
  - `EXPAT_ALLOC_TRACKER_MAXIMUM_AMPLIFICATION_DEFAULT`
  - `EXPAT_ALLOC_TRACKER_ACTIVATION_THRESHOLD_DEFAULT`
  - `EXPAT_MALLOC_ALIGNMENT`
  - `EXPAT_MALLOC_PADDING`
- Internal/test declarations:
  - `_INTERNAL_trim_to_complete_utf8_characters`
  - `testingAccountingGetCountBytesDirect`
  - `testingAccountingGetCountBytesIndirect`
  - `unsignedCharToPrintable`
  - testing allocators `expat_malloc`, `expat_free`, `expat_realloc`
  - globals `g_reparseDeferralEnabledDefault`, `g_bytesScanned`

## Control flow
- Mostly compile-time branching:
  - chooses register-parameter calling conventions for GCC+i386
  - normalizes `inline`
  - picks format strings based on Windows, MinGW, `ULONG_MAX`, and Emscripten
  - conditionally exposes testing hooks under `XML_TESTING`
  - conditionally exposes accounting helpers when `XML_GE == 1`
- Runtime behavior affected by this file comes from defaults:
  - attack-protection thresholds become initial parser settings
  - `g_reparseDeferralEnabledDefault` provides a mutable testing/behavior knob.

## Dependencies
- Includes `<limits.h>`, `<stddef.h>`, and local `expat.h`.
- Relies on compiler macros such as `__GNUC__`, `_WIN32`, `_WIN64`, `EMSCRIPTEN`, and `XML_TESTING`.

## Integration points
- Consumed by Expat implementation files, not clients.
- Bridges internal code to public `XML_Parser` by including `expat.h`.
- The security defaults map directly to public setter APIs declared in `expat.h`.
- Testing builds and generalized-entity builds pick up extra diagnostics and helper entry points from here.

## Risks
- Format-specifier logic is platform-sensitive and easy to get wrong in subtle ways on MinGW, Windows, or unusual data-model targets.
- Security defaults are embedded policy; changing them affects denial-of-service posture and memory amplification tolerance.
- Because this file redefines `inline` and calling convention macros, it can interact poorly with compiler quirks if included in unexpected contexts.

## Test/build signals
- Build signal: multi-platform compilation is the main validation, especially around format macros and calling-convention branches.
- Security signal: tests covering amplification thresholds or allocation tracking implicitly validate the default constants here.
- Testing signal: `XML_TESTING` builds rely on the extra allocator and counter declarations being consistent with the implementation.
