# Research: sources/automake/t/java-sources.sh

## Purpose
Test definition of automake-generated private Makefile variable '$(am__java_sources)'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `foodir = $(prefix)`, `foo_JAVA = a.java`, `dist_foo_JAVA = b.java`, `nodist_foo_JAVA = c.java`, `nobase_foo_JAVA = d.java`, `nobase_dist_foo_JAVA = e.java`, `nobase_nodist_foo_JAVA = f.java`
- explicit make targets/rules: `.PHONY`, `debug`, `got`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `foodir`, `foo_JAVA`, `dist_foo_JAVA`, `nodist_foo_JAVA`, `nobase_foo_JAVA`, `nobase_dist_foo_JAVA` and defines helper targets like `.PHONY`, `debug`, `got`.
- Additional fixtures are created in the temporary tree, including `exp`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE debug`, `$MAKE got`.
- The script decides success or failure through assertions like `diff exp got`.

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
- Primary success signals are shell assertions such as `diff exp got`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
