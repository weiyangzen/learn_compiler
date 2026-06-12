# Research: sources/automake/t/java-noinst.sh

## Purpose
Make sure that noinst_JAVA causes generated *.class files not to be installed.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `noinst_JAVA = 1.java`, `dist_noinst_JAVA = 2.java`, `nodist_noinst_JAVA = 3.java`, `nobase_noinst_JAVA = 4.java`, `nobase_dist_noinst_JAVA = 5.java`, `nobase_nodist_noinst_JAVA = 6.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `noinst_JAVA`, `dist_noinst_JAVA`, `nodist_noinst_JAVA`, `nobase_noinst_JAVA`, `nobase_dist_noinst_JAVA`, `nobase_nodist_noinst_JAVA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$(pwd)/_inst"`.
- The generated rules are executed through `$MAKE`, `$MAKE install`.
- The script decides success or failure through assertions like `test -f Class$i.class`, `test -d _inst && { ls -l _inst; exit 1; }`.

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

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f Class$i.class`, `test -d _inst && { ls -l _inst; exit 1; }`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
