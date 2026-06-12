# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_s64.c

## Purpose
This file validates signed 64-bit SVE integer negate lowering. It checks that `svneg` selects integer `neg` with the expected predicate behavior.

## Important APIs/Data Structures
Important APIs are `svneg_s64_m`, `svneg_s64_z`, `svneg_s64_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness uses `TEST_UNIFORM_Z`, and the main vector type is `svint64_t`.

## Control Flow
The file covers tied and untied variants for merge, zeroing, and `_x` modes. Regex comments verify the exact setup for direct destination reuse versus `movprfx`-seeded destination creation.

## Dependencies
It depends on `test_sve_acle.h` and the common DejaGnu `check-function-bodies` verification footer.

## Integration Points
This test ties ACLE signed 64-bit negate to the backend SVE integer `neg` instruction. It confirms that overload-based entry points behave the same as the explicitly typed forms.

## Risks
The main risk is backend lowering drift around unary integer operations, especially if shared with other widths or floating-point logic. The regexes are also sensitive to allocator-driven setup changes.

## Test/Build Signals
The build signal is a passing `check-function-bodies` scan over 8 functions. Expected instructions include `neg`, `mov`, and `movprfx`.
