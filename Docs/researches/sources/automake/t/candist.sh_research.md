# Research: sources/automake/t/candist.sh

## Purpose
Negative distribution test that ensures invalid distribution-related declarations are rejected rather than silently packaged. The name and behavior indicate focus on `can dist` semantics for problematic inputs.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_OUTPUT`.
- Harness/tool entry points used directly: `AUTOMAKE_fails`.
- It uses `AUTOMAKE_fails`, a minimal `configure.ac`/`Makefile.am`, and stderr matching rather than any local helpers.

## Control Flow
The script creates a deliberately invalid distribution setup, runs the minimal Autotools path needed to trigger Automake's semantic checks, and expects an explicit failure.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`.
- Dependencies are the main test harness and Autotools front-end commands.

## Integration Points
It protects the distribution-validation layer, complementing positive `distcheck`-oriented tests elsewhere in the subset.

## Risks
The exact reason for rejection is parser/semantic specific, so message wording changes can break the test even if rejection still happens. That is acceptable because the user-visible diagnostic is part of the contract.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `AUTOMAKE_fails`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by (at your option) any later version. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the.
- The signal is an Automake failure on the malformed distribution input rather than a later build-time failure.
