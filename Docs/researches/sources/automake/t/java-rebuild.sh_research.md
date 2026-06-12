# Research: sources/automake/t/java-rebuild.sh

## Purpose
Test rebuild rules for Java class files.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_JAVACFLAGS = -verbose`, `foodir = $(datadir)/java`, `foo_JAVA = a.java`, `dist_foo_JAVA = d.java`, `nodist_foo_JAVA = n.java`, `nobase_foo_JAVA = Nobase.java`, `nobase_dist_foo_JAVA = NobaseDist.java`, `nobase_nodist_foo_JAVA = NobaseNoDist.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_JAVACFLAGS`, `foodir`, `foo_JAVA`, `dist_foo_JAVA`, `nodist_foo_JAVA`, `nobase_foo_JAVA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`, `$MAKE`, `$MAKE`.
- The script decides success or failure through assertions like `test -f classfoo.stamp`, `test -f $cls.class`, `is_newest $cls.class older`, `while test $# -gt 0; do`, `is_newest classfoo.stamp older`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'javac'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f classfoo.stamp`, `test -f $cls.class`, `is_newest $cls.class older`, `while test $# -gt 0; do`, `is_newest classfoo.stamp older`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
