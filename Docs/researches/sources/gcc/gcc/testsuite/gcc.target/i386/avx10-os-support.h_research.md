# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10-os-support.h

## Purpose
- This header performs the low-level OS-state check required before executing AVX10 instructions in runtime tests.
- It reads XCR0 through `xgetbv` and verifies that the required SIMD, mask, and high-ZMM state components are enabled by the host OS.

## Important APIs/data structures
- Preprocessor surface: XCR_XFEATURE_ENABLED_MASK, XSTATE_FP, XSTATE_SSE, XSTATE_YMM, XSTATE_OPMASK, XSTATE_ZMM, XSTATE_HI_ZMM.
- Named functions: avx10_os_support.
- The key constants are `XCR_XFEATURE_ENABLED_MASK`, `XSTATE_FP`, `XSTATE_SSE`, `XSTATE_YMM`, `XSTATE_OPMASK`, `XSTATE_ZMM`, and `XSTATE_HI_ZMM`.

## Control flow
- The only path executes `xgetbv`, builds the required state mask, and returns a boolean that the caller uses to skip or run AVX10 code.

## Dependencies
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The header is shared infrastructure for multiple AVX10 tests in `gcc.target/i386`, so changes here ripple across many otherwise independent regressions.

## Risks
- Inline assembly creates a maintenance risk because register naming, dialect assumptions, and clobber interactions must stay aligned with the x86 backend.
- The OS support probe assumes a specific XCR0 mask contract; if AVX10 enablement requirements evolve, this helper can silently skip otherwise valid hosts.

## Test/build signals
- File variant: header.
- Runtime signal: unsupported hosts are skipped cleanly instead of failing the suite.
