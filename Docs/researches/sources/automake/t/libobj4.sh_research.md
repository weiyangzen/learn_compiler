# Research: sources/automake/t/libobj4.sh

## Purpose
Shell-based Automake regression test that exercises `libobj4.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_PROG_CC`, `AC_REPLACE_FUNCS([foo])`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `bin_PROGRAMS`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `Makefile.am`, `configure.ac`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Touches the Autoconf libobj pipeline: generated `configure.ac` content influences `LIBOBJS` or `LTLIBOBJS`, which Automake maps into source, dependency, link, and distribution rules.

## Risks
- Main risk is regression in generated build logic or diagnostics that the source treats as stable.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Generated artifacts examined or relied on: `Makefile.am`, `configure.ac`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
