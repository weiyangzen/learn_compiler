# Research: sources/automake/t/java2.sh

## Purpose
Make sure that Java rules doesn't attempt to run javac when there is no classes to compile. Report from Braden McDaniel.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_CONDITIONAL(WITH_JDK, false)`, `AC_OUTPUT`
- key `Makefile.am` assignments: `JAVAC = false`, `JAVAROOT = $(top_builddir)/java`, `JAVA_FILES = MyClass1.java`, `noinst_JAVA = $(JAVA_FILES)`, `EXTRA_DIST = $(JAVA_FILES)`
- Automake conditionals present in `Makefile.am`: `if WITH_JDK`, `endif`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_CONDITIONAL(WITH_JDK, false); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `JAVAC`, `JAVAROOT`, `JAVA_FILES`, `noinst_JAVA`, `EXTRA_DIST`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
