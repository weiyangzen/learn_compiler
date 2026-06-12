# Research: sources/dtc/tests/utilfdt_test.c

## Purpose
This file unit-tests the `utilfdt_decode_type()` parser used by dtc utility frontends. It checks valid modifier/type combinations, invalid trailing characters, and arbitrary garbage strings so callers can trust command-line type decoding.

## Important APIs/data structures
- Internal helpers `check`, `checkfail`, and `check_sizes` centralize assertions.
- Primary API under test is `utilfdt_decode_type(const char *fmt, int *type, int *size)`.
- Accepted type characters are `i`, `u`, `x`, `s`, and `r`; accepted modifiers are empty, `b`/`hh`, `h`, and `l`.

## Control flow
- `check_sizes` synthesizes format strings by inserting each type character after a modifier prefix.
- `test_utilfdt_decode_type` validates expected size mappings, then iterates the printable ASCII range to confirm all unrelated one-character formats fail.
- It also checks malformed suffix/prefix arrangements and a long arbitrary sentence for hard failure.

## Dependencies
- Depends on `util.h` for the function declaration.
- Depends on the test harness for failure reporting.

## Integration points
- Protects CLI tools that print or parse property data using the shared utilfdt formatting mini-language.
- Serves as the direct consumer-side contract for comments documented in `util.h`.

## Risks
- The test does not exercise every multi-character malformed pattern, only representative ones.
- It does not validate downstream printing behavior after decode succeeds.

## Test/build signals
- This is a pure unit test with no external fixture blob.
- The exhaustive printable-ASCII loop is a strong signal that parser rejection behavior matters as much as acceptance behavior.
