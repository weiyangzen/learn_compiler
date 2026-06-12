# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_IMPORT_FILE/TARGET_LINKER_LIBRARY_FILE-non-valid-target-stderr.txt

## Purpose
- Captures the expected `stderr` diagnostics for the paired RunCMake scenario, usually as regex-friendly text that tolerates variable line numbers while locking down semantic wording.

## Important APIs/Data Structures
- Data structure is an expected output transcript, often containing regex escapes so the harness can match variable source locations.

## Control Flow
- The RunCMake harness compares actual `stderr` output from the same-basename scenario against this file after configure, generate, or build execution.

## Dependencies
- Depends on the triggering `.cmake` or build fixture and on the test runner's output normalization rules.

## Integration Points
- Acts as the externally visible oracle for negative-path coverage, especially for generator-expression validation errors and policy diagnostics.

## Risks
- Exact diagnostics are brittle: wording, punctuation, escaping, call stacks, or backend-specific prefixes can change without a functional regression.

## Test/Build Signals
- A passing test requires the observed `stderr` stream to match this expectation closely enough for the RunCMake comparator.
