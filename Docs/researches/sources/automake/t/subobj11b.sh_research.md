# Research: sources/automake/t/subobj11b.sh

## Purpose
Test that automake works around a bug of Solaris Make. The bug is the following.  If we have a Makefile containing a file inclusion like this: include .//foo.mk Solaris make fails with a message like: make: ... can't find '/foo.mk': No such file or directory make: fatal error ... read of include file '/foo.mk' failed (even if the file 'foo.mk' exists). The error disappear by collapsing the repeated slash '/' characters into a single one. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_PROG_CC`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `foo_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '\.P' Makefile.in # For debugging.`; `grep '//.*foobar\.P' Makefile.in && exit 1`; `grep "[ 	]//server/$d\\\$(DEPDIR)/$b\\.Po" Makefile.in`; `grep "\$(DEPDIR)/foobar$i\\.Po" Makefile.in`.
