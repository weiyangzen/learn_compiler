# Research: sources/coccinelle/ci/test-script.sh

## Purpose
This CI shell script runs the core compiled test workload for Coccinelle from a fixed CI workspace path. It exercises the optimized `spatch.opt` binary against C tests, C++ tests, and spacing-related tests.

## Important APIs/Data Structures
- Shell options: `set -e -x`
  - `-e` aborts on failure.
  - `-x` traces executed commands for CI logs.
- Commands executed:
  - `cd /home/ci/coccinelle`
  - `./spatch.opt --ctestall`
  - `./spatch.opt --cpptestall`
  - `./spatch.opt --test-spacing`

## Control Flow
1. The script enables fail-fast and command tracing.
2. It changes into the expected CI checkout directory.
3. It runs three test suites in sequence using the optimized binary.
4. Any failure terminates the script and marks the CI job unsuccessful.

## Dependencies
- Requires a built `spatch.opt` executable in `/home/ci/coccinelle`.
- Depends on the repository test data and the binary understanding the `--ctestall`, `--cpptestall`, and `--test-spacing` switches.

## Integration Points
- This is a CI entrypoint rather than a developer convenience script.
- It couples the CI environment to a specific checkout path and to the optimized build artifact, making it part of the automated regression gate.

## Risks
- Hardcoded absolute path reduces portability outside the CI environment.
- The script assumes build steps already completed successfully.
- It provides no setup, cleanup, or artifact collection; failures must be diagnosed from traced command output alone.

## Test/Build Signals
- Very strong test signal: this file explicitly defines the CI regression surface for three important test classes.
- The use of `spatch.opt` instead of a bytecode binary indicates performance and production-like behavior matter in CI validation.
