# Research: sources/automake/t/java-extra.sh

## Purpose
Check use of EXTRA with the JAVA primary.  Also test interaction of JAVA with conditionals (it's natural to test it here, since EXTRA_JAVA exists mostly for ensuring interoperation with Automake conditionals).

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_CONDITIONAL([COND], [test x"$cond" = x"yes"])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `javadir = $(pkgdatadir)/java`, `EXTRA_JAVA = Class1.java Class2.java Class3.java`, `java_JAVA = Class1.java`, `java_JAVA += Class2.java`, `java_JAVA += Class3.java`, `CLEANFILES = Class3.java`
- explicit make targets/rules: `Class3.java`
- Automake conditionals present in `Makefile.am`: `if COND`, `else !COND`, `endif !COND`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_CONDITIONAL([COND], [test x"$cond" = x"yes"]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `javadir`, `EXTRA_JAVA`, `java_JAVA`, `java_JAVA +`, `java_JAVA +`, `CLEANFILES` and defines helper targets like `Class3.java`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure cond=yes`, `./configure cond=no`.
- The generated rules are executed through `$MAKE`, `$MAKE distclean`, `$MAKE`.
- The script decides success or failure through assertions like `test -f Class1.class`, `test -f Class2.class`, `test ! -e Class3.class`, `test ! -e Class3.java`, `test ! -e Class2.class`, `test -f Class3.class`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `javac`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f Class1.class`, `test -f Class2.class`, `test ! -e Class3.class`, `test ! -e Class3.java`, `test ! -e Class2.class`, `test -f Class3.class`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
