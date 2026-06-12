# Research: sources/flex/tests/testmaker.sh

## Purpose
This shell script assembles a complete Flex source file from a backend-neutral ruleset and the backend-dependent boilerplate in `testmaker.m4`. It is the main generator used by the suite to explode one logical test into multiple backend and option variants.

## Important APIs/Data Structures
Important shell-level interfaces include `getopts`, the `m4def()` helper, and state variables such as `SRCDIR`, `TEXTFILES`, `backend`, `options`, `serialization`, and `verification`. The script parses the target filename itself to derive the ruleset stem, backend, and option modifiers.

## Control Flow
The script parses flags, validates that the target ends in `.l`, tokenizes the filename into stem and backend/options, maps suffixes like `r`, `c99`, `ser`, `ver`, and compression codes into backend and `%option` strings, then emits a stream of M4 `define()` calls, the contents of `testmaker.m4`, the selected rules before `###`, and the postamble marker. Optionally, it also extracts the text fixture after `###` into a same-stem `.txt` file.

## Dependencies
It depends on a POSIX shell, `m4`, `sed`, `tr`, the presence of `<stem>.rules`, and the backend template file `testmaker.m4`. The generated output further depends on Flex and the rest of the test build.

## Integration Points
This is the generator invoked by `ruleset.sh` and referenced directly in emitted Make rules. It bridges abstract test rulesets to concrete scanner sources and optional runtime input fixtures.

## Risks
A lot of semantics are encoded in filename parsing, so naming mistakes can silently change generated options. There is also a typo risk in option mappings, because emitted `%option` text is built from shell strings rather than validated structures.

## Test/Build Signals
Successful execution creates a valid `.l` file and, when `-t` is used, a matching `.txt` extracted from the ruleset tail. Downstream signals are successful Flex generation and test execution for the produced artifacts.
