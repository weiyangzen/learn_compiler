# Research: sources/ccache/ci/collect-testdir

## Purpose
This helper archives the `testdir` directory produced by tests so CI can preserve it as an artifact for later inspection.

## Important APIs/Data Structures
- Candidate directories: `testdir` or `build/testdir`.
- External tool: `tar -caf`.
- Output artifact: `testdir.tar.xz`.

## Control Flow
The script checks for `testdir` at the repository root, then under `build/`. If neither exists it emits a message and exits successfully; otherwise it compresses the discovered directory.

## Dependencies
It depends only on a prior test run having materialized a matching `testdir` directory and on `tar` supporting xz compression.

## Integration Points
- Typically run as a post-failure or post-test CI step.
- Couples loosely to test harness layout rather than to specific code modules.

## Risks
Directory detection is intentionally narrow. If test output moves, the script quietly stops producing artifacts instead of failing the build.

## Test/Build Signals
The presence of `testdir.tar.xz` is the signal. The script treats missing test output as non-fatal, so downstream CI must decide whether absence matters.
