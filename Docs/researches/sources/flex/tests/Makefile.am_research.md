# Research: sources/flex/tests/Makefile.am

## Purpose
This Automake file defines the flex test suite build and execution harness. It enumerates test binaries and scripts, customizes how different test extensions are run, wires generated scanners into compilation rules, and controls distribution/cleanup of generated test artifacts.

## Important APIs/Data Structures
- Core Automake variables:
  - `TESTS`
  - `TEST_EXTENSIONS`
  - `check_PROGRAMS`
  - `EXTRA_DIST`
  - `CLEANFILES`
- Custom log compilers:
  - `LOG_COMPILER`
  - `DIRECT_LOG_COMPILER`
  - `CN_LOG_COMPILER`
  - `I3_LOG_COMPILER`
  - `PTHREAD_LOG_COMPILER`
  - `OPT_LOG_COMPILER`
  - `SER_LOG_COMPILER`
  - `VER_LOG_COMPILER`
- Build/test driver variables:
  - `FLEX`
  - `TESTOPTS`
  - `RULESETS`
- Custom generation rules for `.l`, `.ll`, and `.lll` inputs plus header dependencies.

## Control Flow
1. Automake uses `TEST_EXTENSIONS` to route test files to specialized wrapper scripts or option sets.
2. `check_PROGRAMS` enumerates compiled test executables for ordinary, direct, C++, reentrant, pthread, and Bison-related scenarios.
3. Pattern rules invoke the freshly built `$(top_builddir)/src/flex` with `TESTOPTS = -L` to generate C/C++ scanner sources from `.l`, `.ll`, and `.lll` files.
4. Numerous dependency rules ensure generated headers exist before compiling test mains that include them.
5. `dist-hook` removes generated scanner outputs from release tarballs, and `CLEANFILES` lists the same artifacts for local cleanup.
6. Ruleset-driven tests are generated through `ruleset.sh` into `ruleset.am`, which is then included.

## Dependencies
- Automake/Autoconf conventions and variables.
- Test wrapper scripts:
  - `testwrapper.sh`
  - `testwrapper-direct.sh`
  - `options.cn`
  - `ruleset.sh`
- Built flex executable at `$(top_builddir)/src/flex`.

## Integration Points
- This file is the primary executable specification of what flex considers covered behavior.
- It exercises features defined throughout the listed source files: Bison bridges, prefixes, headers, `%top`, reentrancy, serialized tables, C++ modes, and multiple-scanner support.
- The ruleset mechanism expands compact `.rules` descriptions into many concrete tests, increasing coverage without manually listing every program.

## Risks
- The Makefile is complex and partly generated (`ruleset.am`), so dependency mistakes can cause flaky or configuration-sensitive failures.
- Generated-header bootstrap rules are fragile because they intentionally rebuild scanner sources if expected headers are missing.
- Distribution cleanup relies on `CLEANFILES` staying exhaustive; drift can leak generated artifacts into release tarballs.

## Test/Build Signals
- This file itself is the test/build signal source for the `sources/flex` subset.
- Feature-specific categories are visible directly:
  - Bison integration via `bison_*`
  - header generation via `header_*`
  - multiple scanner support via `multiple_scanners_*`
  - backend/table options via `tableopts`-driven wrappers
  - `%top`, prefixes, pthread, and yyextra coverage via dedicated test programs
