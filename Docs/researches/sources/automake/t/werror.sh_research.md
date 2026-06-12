# Research: sources/automake/t/werror.sh

## Purpose
Very small regression test that `-Werror` does not break `--add-missing` helper installation.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake warning policy resolution. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
These tests pin down precedence between CLI options, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, and strictness presets, so regressions usually alter diagnostics rather than build artifacts.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
