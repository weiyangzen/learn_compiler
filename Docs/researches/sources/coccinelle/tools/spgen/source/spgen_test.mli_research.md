# Research: sources/coccinelle/tools/spgen/source/spgen_test.mli

## Purpose
Declares the single public regression-test entry point for `spgen`.

## Important APIs/Data Structures
- `regression_test : test_dir:string -> unit`

## Control Flow
The interface intentionally hides the fixture discovery, diffing, and score reporting details behind one function.

## Dependencies
Only a test-directory string is exposed in the signature.

## Integration Points
Used by `main.ml` to provide the `--test` CLI mode.

## Risks
Since the API is so narrow, any caller wanting partial test behavior must duplicate implementation logic instead of reusing smaller pieces.

## Test/Build Signals
A successful run of `regression_test` is the primary verification path for the entire `spgen` subsystem.
