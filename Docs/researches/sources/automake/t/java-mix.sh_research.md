# Research: sources/automake/t/java-mix.sh

## Purpose
Check that the JAVA primary can be used freely in the same Makefile.am with proper combinations of the 'dist_', 'nodist_' and 'nobase_' modifiers.  Also check that '.java' files are not distributed by default.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `JAVAC = false`, `javadir = $(prefix)`, `java_JAVA = Class.java`, `dist_java_JAVA = ClassDist.java`, `nodist_java_JAVA = ClassNodist.java`, `nobase_java_JAVA = ClassNobase.java`, `nobase_dist_java_JAVA = ClassNobaseDist.java`, `nobase_nodist_java_JAVA = ClassNobaseNodist.java`
- explicit make targets/rules: `Class.java ClassNodist.java ClassNobase.java ClassNobaseNodist.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `JAVAC`, `javadir`, `java_JAVA`, `dist_java_JAVA`, `nodist_java_JAVA`, `nobase_java_JAVA` and defines helper targets like `Class.java ClassNodist.java ClassNobase.java ClassNobaseNodist.java`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE distdir`.
- The script decides success or failure through assertions like `$AUTOMAKE 2>stderr || { cat stderr >&2; exit 1; }`, `test ! -s stderr`, `test ! -e $distdir/Class.java`, `test -f $distdir/ClassDist.java`, `test ! -e $distdir/ClassNobase.java`, `test -f $distdir/ClassNobaseDist.java`, ....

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
- Primary success signals are shell assertions such as `$AUTOMAKE 2>stderr || { cat stderr >&2; exit 1; }`, `test ! -s stderr`, `test ! -e $distdir/Class.java`, `test -f $distdir/ClassDist.java`, `test ! -e $distdir/ClassNobase.java`, `test -f $distdir/ClassNobaseDist.java`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
