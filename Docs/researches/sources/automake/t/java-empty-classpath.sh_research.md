# Research: sources/automake/t/java-empty-classpath.sh

## Purpose
Java compilation works also when CLASSPATH is unset or empty at compilation time.  See automake bug#9306.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_SRCDIR([org/gnu/bug/Library.java])`, `AC_CONFIG_FILES([`, `org/Makefile`, `org/gnu/Makefile`, `org/gnu/bug/Makefile`, `])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `CLEANFILES = *.class`, `SUBDIRS = org`, `JAVAROOT = ../../..`, `dist_noinst_JAVA = Library.java Application.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_SRCDIR([org/gnu/bug/Library.java]); AC_CONFIG_FILES([; org/Makefile; org/gnu/Makefile; org/gnu/bug/Makefile; ]); ....
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `CLEANFILES`, `SUBDIRS`, `JAVAROOT`, `dist_noinst_JAVA`.
- Additional fixtures are created in the temporary tree, including `org/gnu/bug/Library.java`, `org/gnu/bug/Application.java`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`, `$MAKE clean`, `$MAKE`, `$MAKE clean`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `javac`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
