# Research: sources/automake/t/ax/is

## Purpose
Portable list-equality assertion helper for shell and makefile tests. It compares two whitespace-separated sequences split by a literal `==` marker and fails if they differ after Automake variable expansion or line continuation rewriting.

## Important APIs/Data Structures
- Important state is the `got` list, `exp` list, and `seen_eqeq` delimiter flag. The utility is intentionally simple so tests can call it from make rules or shell assertions.

## Control Flow
It enables `set -e` and `set -u`, scans arguments until it sees `==`, accumulates the left and right list strings, validates there is exactly one delimiter, and finally performs a literal shell-string equality test.

## Dependencies
- It only depends on a Bourne-compatible shell. Many Automake parser/regression tests use it indirectly when checking how `TESTS`, `XFAIL_TESTS`, or similar variables expand in generated makefiles.

## Integration Points
This helper is part of the assertion vocabulary for makefile-variable normalization tests, especially where plain `grep` would be too brittle or order-sensitive.

## Risks
The comparison is whitespace-normalized only through argument splitting, so callers must already understand how the shell tokenizes inputs. Misplaced quoting or multiple `==` markers are treated as usage errors rather than test failures.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test that two whitespace-separated lists are equal..
- Exit `0` means the normalized argument lists match, `1` means the lists differ, and `2` signals malformed invocation.
