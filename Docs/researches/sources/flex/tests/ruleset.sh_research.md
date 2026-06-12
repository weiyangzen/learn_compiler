# Research: sources/flex/tests/ruleset.sh

## Purpose
This shell script generates Automake make rules for backend-parameterized Flex tests derived from `*.rules` sources. It fills the gap where Automake cannot naturally express the required pattern-generation logic for test programs, generated `.l` files, and cleanup lists.

## Important APIs/Data Structures
The main shell-level interfaces are `getopts`, the helper function `compatible()`, and the accumulators `RULESET_TESTS`, `RULESET_REMOVABLES`, and `TESTMAKEROPTS`. It also emits make variables and per-target rules that later become part of `Makefile.am` processing.

## Control Flow
The script parses `-i` and `-t`, prints a generated-rules banner, loops over requested backends, then loops over every `*.rules` file and selected table-option combinations. It prints `_SOURCES` assignments and generation commands, handles a special case for `POSIXLY_CORRECT`, synthesizes `%yydecl` test scripts for each backend, and finally emits aggregate make variables for tests and removable artifacts.

## Dependencies
It depends on POSIX shell behavior, `testmaker.sh`, `testmaker.m4`, `sed`, and a directory populated with `*.rules` files. The generated rules also assume Flex, Automake variables such as `$(srcdir)` and `$(FLEX)`, and executable shell support.

## Integration Points
This script is an upstream generator for the test build system, not a runtime test itself. Its outputs are meant to be included into a Makefile fragment so Automake can compile generated scanners and run them under the existing wrappers.

## Risks
Rule synthesis is stringly typed, so quoting mistakes can silently generate broken Make rules. The backend compatibility filter and special-case naming for case-insensitive filesystems are easy places for coverage gaps or filename mismatches.

## Test/Build Signals
Success is visible when the emitted make fragment defines the expected `_SOURCES`, generator rules, `RULESET_TESTS`, and `RULESET_REMOVABLES`. Failures typically appear later as missing targets, unbuildable generated scanners, or absent cleanup artifacts.
