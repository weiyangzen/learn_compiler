# Research: sources/automake/t/fort4.sh

## Purpose
Test mixing Fortran 77 and Fortran (FC). For now, require the GNU compilers (to avoid some Libtool/Autoconf issues).

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_F77`, `AC_PROG_FC`, `AC_FC_SRCEXT([f90], [],`, `[AC_MSG_FAILURE([$FC compiler cannot create executables], 77)])`, `AC_FC_LIBRARY_LDFLAGS`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_PROGRAMS = hello goodbye`, `hello_SOURCES = hello.f foo.f90 sub/bar.f90`, `goodbye_SOURCES = bye.f90 sub/baz.f`, `goodbye_FCFLAGS =`, `LDADD = $(FCLIBS)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_F77; AC_PROG_FC; AC_FC_SRCEXT([f90], [],; [AC_MSG_FAILURE([$FC compiler cannot create executables], 77)]); AC_FC_LIBRARY_LDFLAGS; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `hello_SOURCES`, `goodbye_SOURCES`, `goodbye_FCFLAGS`, `LDADD`.
- Additional fixtures are created in the temporary tree, including `hello.f`, `bye.f90`, `foo.f90`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`, `./configure`.
- The generated rules are executed through `$MAKE`, `$MAKE distcheck`, `$MAKE distclean`, `$MAKE`.
- The script decides success or failure through assertions like `grep '.\$(FCLINK)' Makefile.in && exit 1`, `test "$subobjs" = 'sub/*.o sub/*.obj'`, `test ! -e bar.o`, `test ! -e bar.obj`, `test ! -e baz.o`, `test ! -e baz.obj`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'g77 gfortran'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '.\$(FCLINK)' Makefile.in && exit 1`, `test "$subobjs" = 'sub/*.o sub/*.obj'`, `test ! -e bar.o`, `test ! -e bar.obj`, `test ! -e baz.o`, `test ! -e baz.obj`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
