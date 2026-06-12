# Research: sources/automake/t/autodist.sh

## Purpose
- Shell regression test focused on check that automake really automatically distributes all the files

## Important APIs/Data Structures
- Harness configuration variables such as `am_create_testdir=empty` steer prerequisites or temporary-directory setup before `test-init.sh` runs.
- Autoconf/Automake inputs are synthesized inline through macros such as `AM_INIT_AUTOMAKE`, `AC_INIT`, `AC_OUTPUT`, `AC_CONFIG_FILES`, `AC_CONFIG_AUX_DIR`.
- Runtime assertions are driven through helpers and tools including `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `MAKE`, `grep`, `./configure`.
- The test materializes temporary project artifacts like `configure.ac`, `Makefile.am`, `&2;`, `/dev/null`, `distfiles.am`, `>`, `$f";`, `$f` to exercise generator behavior in a controlled sandbox.

## Control Flow
- Sets up a throwaway package tree, writes the minimal `configure.ac` / `Makefile.am` / support files needed for the scenario, and then runs the relevant Autotools commands in sequence.
- The assertions are mostly shell-level: command exit status checks, `grep` against generated output or diagnostics, and filesystem probes for expected or forbidden files.
- Within the assigned subset, this file targets the `autodist` area; its file-local comments describe the concrete regression angle as: Check that automake really automatically distributes all the files it advertises to do. Related to automake bug#7819.

## Dependencies
- Depends on the Automake test harness (`test-init.sh`) and the Autotools binaries referenced through environment variables such as `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `AUTOHEADER`, or `MAKE` when those tools are exercised.
- May also require external utilities or feature gates declared in the script itself, for example compiler support, archive tools, shell wrappers, or optional programs detected during the test.

## Integration Points
- Integrates with the `t/` testsuite contract: it is expected to run in isolation inside a disposable directory and validate one narrow Automake or aclocal behavior.
- The generated `configure.ac`, `Makefile.am`, and helper files mimic real package inputs, so the script verifies how Automake-generated build logic interacts with Autoconf output rather than testing shell snippets in isolation.

## Risks
- These tests are sensitive to tool-version differences, platform-specific file timestamps, and diagnostic wording; small upstream changes can break assertions even when the feature still works.
- Most checks are text-based and depend on exact generated files or messages, which makes them strong regression detectors but also somewhat brittle.
- This case explicitly exercises failure or warning paths: checks distribution archive or staging behavior.

## Test/Build Signals
- Observed tool flow includes `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `MAKE`, `grep`, `./configure`, which indicates whether the script is validating command-line parsing, file generation, rebuild behavior, or distribution checks.
- Key success signals are checks distribution archive or staging behavior.
