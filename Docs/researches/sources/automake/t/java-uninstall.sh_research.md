# Research: sources/automake/t/java-uninstall.sh

## Purpose
Check uninstallation of Java class files.

## Important APIs/Data Structures
- local shell functions: `check_uninstallation()`
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `javadir = $(prefix)/java`, `java_JAVA = Foo.java`, `nobase_java_JAVA = Foo2.java`, `nobase_dist_java_JAVA = Bar.java`, `nodist_java_JAVA = Baz.java`, `EXTRA_DIST = Foo.java`, `DISTCLEANFILES = Baz.java Foo2.java`
- explicit make targets/rules: `Foo2.java`, `Baz.java`, `.NOTPARALLEL`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `javadir`, `java_JAVA`, `nobase_java_JAVA`, `nobase_dist_java_JAVA`, `nodist_java_JAVA`, `EXTRA_DIST` and defines helper targets like `Foo2.java`, `Baz.java`, `.NOTPARALLEL`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$(pwd)"/_inst`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE install`.
- The script decides success or failure through assertions like `test ! -e $javadir/aClass.class`, `test ! -e $javadir/bClass.class`, `test ! -e $javadir/Zardoz.class`, `test ! -e $javadir/Baz.class`, `test ! -e $javadir/Baz2.class`, `test   -f $javadir/Foo.class`, ....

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
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -e $javadir/aClass.class`, `test ! -e $javadir/bClass.class`, `test ! -e $javadir/Zardoz.class`, `test ! -e $javadir/Baz.class`, `test ! -e $javadir/Baz2.class`, `test   -f $javadir/Foo.class`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
