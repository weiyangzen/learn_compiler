# Research: sources/automake/t/javasubst.sh

## Purpose
Test to make sure redefining JAVAC with AC_SUBST works.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_SUBST([JAVAC])`
- key `Makefile.am` assignments: `javadir = $(datadir)/java`, `java_JAVA = a.java b.java c.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_SUBST([JAVAC]).
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `javadir`, `java_JAVA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep -i java Makefile.in # For debugging.`, `grep '^JAVAC = *@JAVAC@ *$' Makefile.in`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep -i java Makefile.in # For debugging.`, `grep '^JAVAC = *@JAVAC@ *$' Makefile.in`.
