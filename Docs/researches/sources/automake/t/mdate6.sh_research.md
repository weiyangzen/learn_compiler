# Research: sources/automake/t/mdate6.sh

## Purpose
Shell-based Automake regression test that exercises `mdate6.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Observable command surface: `grep`, `test`, `rm`, `date`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Auxiliary scripts/files referenced directly: `mdate-sh`. The source either stubs them out, copies them in, or validates their generated behavior.
- External tools invoked or assumed: `grep`, `test`, `rm`, `date`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.

## Risks
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- The test includes environment-sensitive edges such as timestamps, VPATH builds, parallelism, readonly trees, or host-shell differences, which are common sources of flakes.

## Test/Build Signals
- Build/test pipeline exercised: `grep`, `test`, `rm`, `date`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `grep`, `exit 1`. These are the explicit pass/fail signals emitted by the source.
