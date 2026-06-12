# Research: sources/bison/build-aux/update-test

## Purpose
Python helper that rewrites Autotest `.at` expectations from failure logs.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Executed as an in-place source-rewriting utility and therefore depends on predictable file syntax in the targeted inputs.

## Integration Points
Bison bootstrap/build infrastructure. It integrates directly with `testsuite.log` output and rewrites source `.at` files under `tests/` based on detected diffs.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts. The parser assumes recognizable `testsuite.log` diff structure and file naming; unexpected log formats can silently skip updates or rewrite the wrong `.at` file.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
