# Research: sources/automake/t/confh4.sh

## Purpose
Test for PR 34. > Description: Automake fails to add -I option to include configuration header indicated like AM_CONFIG_HEADER(magick/config.h) > How-To-Repeat: Use AM_CONFIG_HEADER(subdir/config.h) to place configuration header in subdirectory and observe that it is not included.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AC_PROG_CC`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `foo_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `include/Makefile.am`, `include/config.h.in`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.
- Supporting shell utilities include `grep`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^ *DEFAULT_INCLUDES *=.* -I\$(top_builddir)/include' Makefile.in`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
