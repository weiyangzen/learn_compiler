# Research: sources/automake/t/mdate3.sh

## Purpose
Shell-based Automake regression test that exercises `mdate3.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_CONFIG_AUX_DIR([foo])`, `AC_CONFIG_FILES([Makefile])`, `AC_INIT([$me], [1.0])`, `AM_INIT_AUTOMAKE`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `info_TEXINFOS`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `mv`, `rm`, `date`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.
- The script is multi-phase: it mutates generated inputs after an initial assertion pass to exercise a second code path in the same temporary tree.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.ac`, `Makefile.am`, `textutils.texi`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- Auxiliary scripts/files referenced directly: `missing`, `mdate-sh`, `install-sh`. The source either stubs them out, copies them in, or validates their generated behavior.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `mv`, `rm`, `date`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.

## Risks
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- The test includes environment-sensitive edges such as timestamps, VPATH builds, parallelism, readonly trees, or host-shell differences, which are common sources of flakes.
- Negative-path validation is part of the contract here, so an unexpected success can be just as significant as an outright failure.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `mv`, `rm`, `date`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `grep`, `exit 1`. These are the explicit pass/fail signals emitted by the source.
- Generated artifacts examined or relied on: `configure.ac`, `Makefile.am`, `textutils.texi`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
