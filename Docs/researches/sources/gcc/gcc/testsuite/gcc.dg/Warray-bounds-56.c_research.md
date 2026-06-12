# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-56.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/91582 - missing heap overflow detection for strcpy The -Warray-bounds instances here probably should be replaced by -Wstringop-overflow when it detects these overflows (see also the xfails in Wstringop-overflow-25.c).

## Important APIs/Data Structures
- Functions under test: test_strcpy_flexarray, test_strcpy_malloc_flexarray.
- Data structures: struct Flex.
- Macros driving the scenario: INT_MAX, INT_MIN, ATTR, NOIPA, S36, S, T.
- Includes: range.h.
- Attributes in play: __VA_ARGS__.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 2 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=8; bogus=2).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.
- String-call wrappers and macros are used to stop some builtin foldings and keep the warning attached to the intended subobject access path.

## Dependencies
- It depends on local helper header `range.h` for range-producing macros and constants, but that header is outside the allowed source set so this report treats it as an opaque test helper.
- Extern declarations supply library or test-harness entry points without needing definitions here: void* malloc (size_t); char* strcpy (char*, const char*); struct Flex fx.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Inlining attributes are part of the scenario because many regressions here are about whether warning context survives IPA or inlining decisions.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Wno-stringop-overflow -ftrack-macro-expansion=0.
- Diagnostic expectations present: warning=8, bogus=2.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
