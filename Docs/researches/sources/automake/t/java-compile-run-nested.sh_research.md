# Research: sources/automake/t/java-compile-run-nested.sh

## Purpose
Test on compilation and execution of Java class files. Also meddle with wrapper scripts, as would be probably seen in a real "UNIX-style" use case. This test uses a typical "nested" source tree setup (i.e., different components/aspects are separated into different subdirectories), and uses the parallel testsuite driver. The sister test 'java-compile-run-flat.sh' do similar checks with a "flat" setup (i.e., everything in the top-level directory), and forcing the use of the older 'serial-tests' driver.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_SUBST([JAVA], [java])`, `AC_CONFIG_SRCDIR([jprog/PkgLocation.jin])`, `AC_SUBST([jprogdatadir],  ['${pkgdatadir}'])`, `AC_SUBST([jprogclassdir], ['${jprogdatadir}/jprog'])`, `AC_CONFIG_FILES([jprog/PkgLocation.java:jprog/PkgLocation.jin])`, `AC_CONFIG_FILES([jprog/Makefile bin/Makefile tests/Makefile])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `SUBDIRS = bin jprog tests`, `jprog_doing_installcheck=yes $(MAKE) $(AM_MAKEFLAGS) check`, `bin_SCRIPTS = jprog`, `edit_script = sed -e 's|[@]JAVA@|$(JAVA)|g' \`, `EXTRA_DIST = jprog.sh`, `CLEANFILES = jprog`, `dist_jprogclass_JAVA = Main.java HelloStream.java`, `nodist_jprogclass_JAVA = PkgLocation.java`, `AM_TESTS_ENVIRONMENT = \`, `jprog_classpath='$(abs_top_builddir):$(abs_top_srcdir)'; \`, `PATH='$(abs_top_builddir)/bin$(PATH_SEPARATOR)'$$PATH; \`, `PATH='$(prefix)/bin$(PATH_SEPARATOR)'$$PATH; \`
- additional `Makefile.am` assignments beyond the first 12: 4 more
- explicit make targets/rules: `test-built`, `test-installed`, `run-installed`, `check-local`, `installcheck-local`, `.PHONY`, `.NOTPARALLEL`, `jprog`
- Automake conditionals present in `Makefile.am`: `if find $(prefix) | grep '\.stamp$$'; then exit 1; else :; fi`, `if test x"$$jprog_doing_installcheck" != x"yes"; then \`, `else \`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_SUBST([JAVA], [java]); AC_CONFIG_SRCDIR([jprog/PkgLocation.jin]); AC_SUBST([jprogdatadir],  ['${pkgdatadir}']); AC_SUBST([jprogclassdir], ['${jprogdatadir}/jprog']); AC_CONFIG_FILES([jprog/PkgLocation.java:jprog/PkgLocation.jin]); AC_CONFIG_FILES([jprog/Makefile bin/Makefile tests/Makefile]); ....
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `SUBDIRS`, `jprog_doing_installcheck`, `bin_SCRIPTS`, `edit_script`, `EXTRA_DIST`, `CLEANFILES` and defines helper targets like `test-built`, `test-installed`, `run-installed`, `check-local`, `installcheck-local`, `.PHONY`.
- Additional fixtures are created in the temporary tree, including `bin/jprog.sh`, `jprog/PkgLocation.jin`, `jprog/Main.java`, `jprog/HelloStream.java`, `tests/simple.test`, `tests/prefix.test`, `tests/stdout.test`, `tests/stderr.test`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$(pwd)/_inst"`.
- The generated rules are executed through `$MAKE check`, `$MAKE install`, `$MAKE test-installed`, `$MAKE run-installed`.
- The script decides success or failure through assertions like `cat > tests/simple.test <<'END'`, `cat > tests/prefix.test <<'END'`, `cat > tests/stdout.test <<'END'`, `cat > tests/stderr.test <<'END'`, `cat > tests/badarg.test <<'END'`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'java javac'`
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

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `cat > tests/simple.test <<'END'`, `cat > tests/prefix.test <<'END'`, `cat > tests/stdout.test <<'END'`, `cat > tests/stderr.test <<'END'`, `cat > tests/badarg.test <<'END'`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
