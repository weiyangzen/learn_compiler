# Research: sources/automake/t/am-prog-cc-c-o.sh

## Purpose
- Shell regression test focused on check that uses of the obsolescent AM_PROG_CC_C_O macro doesn't

## Important APIs/Data Structures
- Harness configuration variables such as `required=gcc` steer prerequisites or temporary-directory setup before `test-init.sh` runs.
- Autoconf/Automake inputs are synthesized inline through macros such as `AC_OUTPUT`, `AM_PROG_CC_C_O`.
- Runtime assertions are driven through helpers and tools including `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `MAKE`, `grep`, `./configure`.
- The test materializes temporary project artifacts like `Makefile.am`, `foo.c`, `acinclude.m4` to exercise generator behavior in a controlled sandbox.

## Control Flow
- Sets up a throwaway package tree, writes the minimal `configure.ac` / `Makefile.am` / support files needed for the scenario, and then runs the relevant Autotools commands in sequence.
- The assertions are mostly shell-level: command exit status checks, `grep` against generated output or diagnostics, and filesystem probes for expected or forbidden files.
- Within the assigned subset, this file targets the `automake macro/option` area; its file-local comments describe the concrete regression angle as: Check that uses of the obsolescent AM_PROG_CC_C_O macro doesn't cause spurious warnings or errors.  Suggested by Eric Blake. We need gcc for for two reasons:

## Dependencies
- Depends on the Automake test harness (`test-init.sh`) and the Autotools binaries referenced through environment variables such as `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `AUTOHEADER`, or `MAKE` when those tools are exercised.
- May also require external utilities or feature gates declared in the script itself, for example compiler support, archive tools, shell wrappers, or optional programs detected during the test.

## Integration Points
- Integrates with the `t/` testsuite contract: it is expected to run in isolation inside a disposable directory and validate one narrow Automake or aclocal behavior.
- The generated `configure.ac`, `Makefile.am`, and helper files mimic real package inputs, so the script verifies how Automake-generated build logic interacts with Autoconf output rather than testing shell snippets in isolation.

## Risks
- These tests are sensitive to tool-version differences, platform-specific file timestamps, and diagnostic wording; small upstream changes can break assertions even when the feature still works.
- Most checks are text-based and depend on exact generated files or messages, which makes them strong regression detectors but also somewhat brittle.

## Test/Build Signals
- Observed tool flow includes `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `MAKE`, `grep`, `./configure`, which indicates whether the script is validating command-line parsing, file generation, rebuild behavior, or distribution checks.
- Success is primarily signaled through clean command exits plus follow-up `grep` and `test -f`/`test ! -e` assertions over generated artifacts.
