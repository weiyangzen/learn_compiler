# Research: sources/automake/t/ax/test-init.sh

## Purpose
Thin bootstrap that composes `test-lib.sh` and `am-test-lib.sh` and then calls `am_test_setup`. It is the standard entry point sourced by most Automake test drivers.

## Important APIs/Data Structures
- Sourced helpers: `test-lib.sh`, `am-test-lib.sh`.
- Harness/tool entry points used directly: `am_test_setup`.
- There are no local functions; its effective API is the exported environment produced by sourcing the two harness libraries and calling `am_test_setup`.

## Control Flow
The file sources `test-lib.sh`, then `am-test-lib.sh`, and immediately runs `am_test_setup`, which performs requirement checks, trap installation, test-directory creation, and context logging.

## Dependencies
- Direct helper dependencies: `test-lib.sh`, `am-test-lib.sh`.
- It directly depends on both harness libraries and indirectly on all helper utilities they require.

## Integration Points
Almost every listed `t/*.sh` script uses this file, so it is the common composition point for plain-shell tests, TAP-capable tests, and helper-heavy build/setup tests.

## Risks
Its logic is small but high-impact: sourcing order matters because `am-test-lib.sh` assumes the base primitives from `test-lib.sh` already exist. Any bootstrap change can cascade across the full test subset.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `am_test_setup`.
- The file's opening comments frame the scenario as: -*- shell-script -*- it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the.
- The main signal is successful harness initialization, visible through created test directories, enabled tracing, and availability of helper functions in downstream scripts.
