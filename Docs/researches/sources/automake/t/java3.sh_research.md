# Research: sources/automake/t/java3.sh

## Purpose
Make sure that Java rules don't attempt to compile or install *.java files when there are none. Report from Johannes Nicolai (PR/441).

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_CONDITIONAL([WHO_CARES], [false])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `JAVA_FILES = MyClass1.java`, `javadir = $(prefix)/java`, `java_JAVA = $(JAVA_FILES)`
- Automake conditionals present in `Makefile.am`: `if WHO_CARES`, `endif`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_CONDITIONAL([WHO_CARES], [false]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `JAVA_FILES`, `javadir`, `java_JAVA`.
- Additional fixtures are created in the temporary tree, including `MyClass1.java`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$(pwd)/_inst"`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE distcheck`.
- The script decides success or failure through assertions like `test ! -e _inst`.

## Dependencies
- `test-init.sh` harness bootstrap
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
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -e _inst`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
