# Research: sources/automake/t/comments-escaped-in-var.sh

## Purpose
Negative test for comments escaped inside variable definitions, ensuring Automake diagnoses the construct instead of rewriting it silently.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_OUTPUT`.
- Harness/tool entry points used directly: `AUTOMAKE_fails`.
- Important artifacts are hand-written `Makefile.am` snippets containing comments in tricky positions, plus Automake generation, diagnostics, and sometimes configure/build execution. Some variants additionally use `AM_CONDITIONAL`, `TESTS`, or multiline variable definitions to stress parser context.

## Control Flow
Each file writes a minimal commented fixture, runs the relevant Autotools commands, and then either expects success with preserved formatting or a deliberate failure with a targeted stderr match. The configure/build variants extend beyond static inspection to ensure comment handling does not perturb generated runtime behavior.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`.
- Dependencies are mostly the main test harness, Autotools, `grep`/`sed`, and in the positive cases `configure` plus sometimes `make`.

## Integration Points
These tests protect comment lexing and stripping rules across variable definitions, conditionals, recipes, and multiline lists. That logic is surprisingly central because comments can appear almost anywhere in user `Makefile.am` files.

## Risks
Parser changes that simplify comment handling can easily alter whitespace, line splicing, or recipe semantics. Some negative cases intentionally encode historical make quirks, so removing them would risk regressing obscure but user-visible behavior.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `AUTOMAKE_fails`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Make sure Automake preserves escaped comments in the output..
- Signals include exact Automake diagnostics, absence of non-comment lines inside preserved comment blocks, successful configure/build runs, and correct final variable contents such as the normalized `TESTS` list.
