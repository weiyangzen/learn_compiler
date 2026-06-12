# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-39.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/88956 - ICE: Floating point exception on a memcpy from an zero-length constant array Verify both that memory and string calls with a zero-length array don't cause an ICE, and also that they emit warnings.

## Important APIs/Data Structures
- Functions under test: test_memcpy_s0_1, test_memcpy_s0_2, test_memcpy_s0_0_1, test_memcpy_s0_0_2, test_memcpy_s0_1_1, test_memcpy_s0_1_2, test_memcpy_s1_0_1, test_memcpy_s1_0_2, test_memmove_s0_1, test_memmove_s0_2, test_memmove_s0_0_1, test_memmove_s0_0_2, ... .
- Data structures: struct Empty.
- Macros driving the scenario: NOIPA.
- Attributes in play: noipa.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 22 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=23; bogus=1).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.
- String-call wrappers and macros are used to stop some builtin foldings and keep the warning attached to the intended subobject access path.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: void* memcpy (void*, const void*, size_t); void* memmove (void*, const void*, size_t); char* strcpy (char*, const char*); char* strncpy (char*, const char*, size_t).
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Inlining attributes are part of the scenario because many regressions here are about whether warning context survives IPA or inlining decisions.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: warning=23, bogus=1.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
