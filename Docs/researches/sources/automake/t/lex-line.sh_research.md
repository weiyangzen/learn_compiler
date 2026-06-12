# Research: sources/automake/t/lex-line.sh

## Purpose
Check that automake lex support ensures that lex-generated C files use correct "#line" directives.  Try also with the 'subdir-object' option enabled. See also sister test 'yacc-line.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_FILES([sub/Makefile])`, `AC_PROG_CC`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `SUBDIRS = sub`, `bin_PROGRAMS = foo bar`, `LDADD = $(LEXLIB)`, `bar_LFLAGS = -v`, `foo_SOURCES = zardoz.l`, `bar_SOURCES = dir/quux.l`, `AUTOMAKE_OPTIONS = subdir-objects`, `noinst_PROGRAMS = foo bar`, `LDADD = @LEXLIB@`, `foo_LFLAGS = -v`
- explicit make targets/rules: `zardoz.@OBJEXT@`, `bar-quux.@OBJEXT@`, `foo-zardoz.@OBJEXT@`, `dir/quux.@OBJEXT@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_FILES([sub/Makefile]); AC_PROG_CC; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `SUBDIRS`, `bin_PROGRAMS`, `LDADD`, `bar_LFLAGS`, `foo_SOURCES` and defines helper targets like `zardoz.@OBJEXT@`, `bar-quux.@OBJEXT@`, `foo-zardoz.@OBJEXT@`, `dir/quux.@OBJEXT@`.
- Additional fixtures are created in the temporary tree, including `zardoz.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`.
- The script decides success or failure through assertions like `$EGREP 'line|\.l' $c_outputs`, `grep '#.*line.*build.*\.l' $c_outputs && exit 1`, `$EGREP '#.*line *"?/.*\.l' $c_outputs && exit 1`, `grep '#.*line.*lex\.yy' $c_outputs && exit 1`, `grep "#.*\.l.*\.l" $c_outputs && exit 1`, `grep '#.*line.*"\.\./zardoz\.l"' zardoz.c`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$EGREP 'line|\.l' $c_outputs`, `grep '#.*line.*build.*\.l' $c_outputs && exit 1`, `$EGREP '#.*line *"?/.*\.l' $c_outputs && exit 1`, `grep '#.*line.*lex\.yy' $c_outputs && exit 1`, `grep "#.*\.l.*\.l" $c_outputs && exit 1`, `grep '#.*line.*"\.\./zardoz\.l"' zardoz.c`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
