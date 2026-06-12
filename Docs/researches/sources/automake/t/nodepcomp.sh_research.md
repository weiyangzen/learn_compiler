# Research: sources/automake/t/nodepcomp.sh

## Purpose
Shell-based Automake regression test that exercises `nodepcomp.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Auxiliary scripts/files referenced directly: `depcomp`. The source either stubs them out, copies them in, or validates their generated behavior.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.

## Risks
- Main risk is regression in generated build logic or diagnostics that the source treats as stable.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
