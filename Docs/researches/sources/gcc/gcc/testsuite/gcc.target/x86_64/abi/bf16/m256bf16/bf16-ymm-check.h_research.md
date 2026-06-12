# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/m256bf16/bf16-ymm-check.h

## Purpose
- Acts as the common test harness wrapper for bf16 m256, supplying a `main` that runs `do_test` and converts assertion failures into DejaGnu run results.

## Important APIs/Data Structures
- The header expects the including test file to define `do_test(void)` and then contributes a small `main` wrapper that invokes it, aborting on harness-detected failure.
- It also imports comparison helpers from `bf16-helper.h` or sibling check headers so the tests can compare vector lanes and scalar bf16 values safely.

## Control Flow
- Including translation units provide `do_test`; the header-supplied `main` simply calls it and relies on `abort`/assert-based signaling to tell DejaGnu whether the run passed.

## Dependencies
- Direct includes: `stdlib.h`, `../bf16-helper.h`.
- The header depends on the including test to provide `do_test`, and it in turn depends on `abort`/`assert` style failure paths to surface a failing ABI condition.

## Integration Points
- This header is shared infrastructure for the `bf16 m256` tests rather than a standalone test case, so regressions here would fan out across many listed sources in the same family.

## Risks
- Because it defines `main`, this header is sensitive to inclusion order and the expectation that the translation unit provides exactly one `do_test`. Misuse can surface as duplicate-symbol or missing-entry failures rather than clear ABI assertions.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
