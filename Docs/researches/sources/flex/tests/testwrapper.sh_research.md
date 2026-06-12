# Research: sources/flex/tests/testwrapper.sh

## Purpose
This is the general Flex test launcher used by Makefile-driven tests. It resolves input filenames, supports multiple inputs, optionally redirects stdin, and detects tests that also need a generated tables file.

## Important APIs/Data Structures
Important interfaces are command-line flags `-d`, `-i`, and `-r`, plus state variables `INPUT_DIRECTORY`, `INPUT_NAME`, `INPUT_COUNT`, `USE_REDIRECT`, and `USE_TABLES`. Filename rewriting with `sed` lets it fall back from backend-specific `*_r.txt` or `*_nr.txt` names to generic same-stem fixtures.

## Control Flow
The script parses options, computes default input names from the test executable, tries backend-suffix stripping when files are absent, detects table-serialization tests by executable name, then chooses one of three launch paths: multi-argument execution, single-file execution with or without stdin redirection, or no-input execution.

## Dependencies
It depends on POSIX shell behavior, `basename`, `sed`, filesystem naming conventions, and test binaries whose argument expectations match the wrapper's heuristics. Table-based tests also depend on generated `.tables` files living beside the executable.

## Integration Points
This wrapper is a central integration point for the Flex tests directory. It binds generated executables, data files, and table-serialization artifacts into a uniform runtime contract.

## Risks
The script relies heavily on naming conventions rather than explicit metadata, so unusual test names can evade the heuristics. The table-file detection based on `*ver` and `*ser` patterns is especially convention-driven.

## Test/Build Signals
Like the direct wrapper, it runs under `set -euvx`, so failures are visible in shell trace output. Correct behavior is that tests receive the right combination of argv inputs and stdin redirection and then exit successfully.
