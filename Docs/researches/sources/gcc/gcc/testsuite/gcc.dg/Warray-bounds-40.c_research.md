# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-40.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/88771 - Misleading -Werror=array-bounds error Verify that the warning issued for calls to "bounded" string functions when -Wstringop-overflow is disabled is -Warray-bounds with the right wording.

## Important APIs/Data Structures
- Functions under test: test_memcpy, test_memmove, test_memset, test_stpncpy, test_strncat, test_strncpy, test_strndup, test_strnlen.
- Macros driving the scenario: PTRDIFF_MAX, SIZE_MAX.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 8 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=8).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.
- Each block computes a returned pointer range from `stpncpy`, then probes both negative and positive offsets to verify GCC tracks the returned interior pointer rather than just the destination base.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: void* memcpy (void*, const void*, size_t); void* memmove (void*, const void*, size_t); void* memset (void*, int, size_t); char* stpncpy (char*, const char*, size_t); char* strncat (char*, const char*, size_t); char* strncpy (char*, const char*, size_t); ... .
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Wno-stringop-overflow -Wno-stringop-overread.
- Diagnostic expectations present: warning=8.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
