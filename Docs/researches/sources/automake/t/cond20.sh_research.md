# Research: sources/automake/t/cond20.sh

## Purpose
Negative regression for recursive variable references created through conditional assignments.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_PROG_CC`, `AM_CONDITIONAL`.
- Harness/tool entry points used directly: `AUTOMAKE_fails`.
- Important APIs are `AM_CONDITIONAL`, generated `@COND_TRUE@`/`@COND_FALSE@` substitutions in `Makefile.in`, conditional source/object variables, and in some variants real configure/build execution. Several files also inspect target-count duplication or recursive variable diagnostics rather than only presence/absence.

## Control Flow
The family writes small `configure.ac`/`Makefile.am` fixtures containing one or more conditional blocks, runs Autotools, and then either greps `Makefile.in` for the expected guarded lines or configures and builds the tree under different condition values. Negative variants explicitly expect Automake to reject malformed, recursive, or duplicate conditional constructs with targeted diagnostics.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`.
- Dependencies are the standard harness and Autotools toolchain; the build-oriented variants also rely on `configure`, `make`, and occasionally compiler support or archive helpers.

## Integration Points
Conditionals are a core part of user `Makefile.am` authoring, so this family defends the translation from M4-time condition declarations to makefile-time guarded text and computed source lists.

## Risks
Conditional expansion interacts with parser state, source/object inference, duplicate target coalescing, and recursive variable detection. That makes the family high-value for catching semantic regressions that a simple parse-success test would miss.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `AUTOMAKE_fails`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Regression test for recursion handling in substitution references to.
- Signals include exact `Makefile.in` guard prefixes, successful or failed `./configure` and `make` runs under different condition values, correct object-list generation, and targeted stderr diagnostics for malformed conditional constructs.
