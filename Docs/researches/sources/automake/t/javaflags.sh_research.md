# Research: sources/automake/t/javaflags.sh

## Purpose
Check support for $(JAVACFLAGS) and $(AM_JAVACFLAGS).

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_SUBST([JAVAC], ['$(abs_top_srcdir)'/fake-javac])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `foodir = $(prefix)`, `foo_JAVA = bar.java`, `AM_JAVACFLAGS = __am_flags__`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_SUBST([JAVAC], ['$(abs_top_srcdir)'/fake-javac]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `foodir`, `foo_JAVA`, `AM_JAVACFLAGS`.
- Additional fixtures are created in the temporary tree, including `fake-javac`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `run_make JAVACFLAGS=__user_flags__`.
- The script decides success or failure through assertions like `grep '\$(JAVACFLAGS).*\$(AM_JAVACFLAGS)' Makefile.in && exit 1`, `run_make JAVACFLAGS=__user_flags__`, `grep '__am_flags__.*__user_flags__' javaflags.list`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '\$(JAVACFLAGS).*\$(AM_JAVACFLAGS)' Makefile.in && exit 1`, `run_make JAVACFLAGS=__user_flags__`, `grep '__am_flags__.*__user_flags__' javaflags.list`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
