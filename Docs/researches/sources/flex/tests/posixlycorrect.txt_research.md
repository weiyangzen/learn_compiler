# Research: sources/flex/tests/posixlycorrect.txt

## Purpose
This fixture is the companion input for a `POSIXLY_CORRECT`-style environment test. It reuses `ababab` so the test can isolate environment-driven semantic differences from input differences.

## Important APIs / Data Structures
There are no APIs. The file contains the repeated token sequence `ababab`.

## Control Flow
A scanner reads the single token and resolves any ambiguous regex behavior under the environment-controlled POSIX compatibility mode.

## Dependencies
It depends on a test harness that sets `POSIXLY_CORRECT` or equivalent around scanner execution.

## Integration Points
This file enables direct comparison against `posix.txt` while keeping input constant and varying only runtime compatibility settings.

## Risks
Coverage is narrow and relies heavily on the unseen scanner/test harness to provide meaningful assertions.

## Test / Build Signals
The main signal is changed or confirmed match behavior under `POSIXLY_CORRECT` conditions for the same ambiguous input.
