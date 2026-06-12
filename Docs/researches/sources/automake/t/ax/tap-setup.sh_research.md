# Research: sources/automake/t/ax/tap-setup.sh

## Purpose
Small setup helper that copies a prebuilt TAP test fixture and injects the TAP driver into the current test directory. It exists to keep individual TAP tests focused on the behavior under test rather than repeated setup.

## Important APIs/Data Structures
- Important macros/variables touched: `TEST_LOG_DRIVER`.
- Harness/tool entry points used directly: `fetch_tap_driver`.
- There are no local shell functions; the main external API use is `fetch_tap_driver` plus direct edits to `Makefile.am`. The script's implicit data contract is the existence of `../tap-common-setup.dir` from an earlier preparatory test.

## Control Flow
It sanity-checks the expected source-tree layout, copies the shared fixture tree into the current working directory, fetches `tap-driver`, and appends `TEST_LOG_DRIVER` wiring to `Makefile.am` if needed.

## Dependencies
- External toolchain touchpoints: `$AUTOMAKE`.
- It depends on `fetch_tap_driver` from `am-test-lib.sh`, file-copy utilities like `cp`, and a previously prepared `tap-common-setup.dir` directory.

## Integration Points
Other TAP tests can source or invoke this script to materialize a working TAP harness quickly, which reduces duplicated boilerplate across TAP-related regression tests.

## Risks
The helper is tightly coupled to directory naming and relative paths. If the shared fixture layout changes, all dependent TAP setup flows can fail before the actual behavior under test runs.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `fetch_tap_driver`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Auxiliary shell script that copies the common data and files used by.
- The strongest signals are the presence of copied fixture files and the appended `TEST_LOG_DRIVER = 1000 4 24 27 30 46 100 111 991 1000srcdir)/tap-driver` line in `Makefile.am`.
