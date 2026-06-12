# Research: sources/automake/t/instfail-java.sh

## Purpose
The install rule should honor failures of the install program. Some of these are already caught by 'instmany.sh'. This is the java sister test of 'instfail.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `javadir = $(datadir)/java`, `java_JAVA = java1.java java2.java java3.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `javadir`, `java_JAVA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$instdir"`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE install-data && exit 1`.
- The script decides success or failure through assertions like `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-data && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `javac`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-data && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
