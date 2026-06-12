# Research: sources/automake/t/fort2.sh

## Purpose
Test that AC_FC_SRCEXT(f9x) works as intended: - $(FCFLAGS_f) will be used Cf. 'fort1.sh' and 'link_f90_only.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_FC`, `AC_FC_SRCEXT([f90])`, `AC_FC_SRCEXT([f95])`, `AC_FC_SRCEXT([f03])`, `AC_FC_SRCEXT([f08])`, `AC_FC_SRCEXT([blabla])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = subdir-objects`, `FC = fake-fc`, `bin_PROGRAMS = hello goodbye`, `hello_SOURCES = hello.f90 foo.f95 sub/bar.f95 hi.f03 sub/howdy.f03 \`, `goodbye_SOURCES = bye.f95 sub/baz.f90`, `goodbye_FCFLAGS = --gby`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_FC; AC_FC_SRCEXT([f90]); AC_FC_SRCEXT([f95]); AC_FC_SRCEXT([f03]); AC_FC_SRCEXT([f08]); AC_FC_SRCEXT([blabla]); ....
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `FC`, `bin_PROGRAMS`, `hello_SOURCES`, `goodbye_SOURCES`, `goodbye_FCFLAGS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `run_make -O -- -n \`.
- The script decides success or failure through assertions like `grep '.\$(LINK)'       Makefile.in && exit 1`, `grep '.\$(FCLINK)'     Makefile.in`, `grep '.\$(FCCOMPILE)'  Makefile.in > stdout`, `grep -v '\$(FCFLAGS_f' stdout && exit 1`, `grep '.\$(FC.*\$(FCFLAGS_blabla' Makefile.in && exit 1`, `run_make -O -- -n \`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `gfortran # Required only in order to run ./configure.`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '.\$(LINK)'       Makefile.in && exit 1`, `grep '.\$(FCLINK)'     Makefile.in`, `grep '.\$(FCCOMPILE)'  Makefile.in > stdout`, `grep -v '\$(FCFLAGS_f' stdout && exit 1`, `grep '.\$(FC.*\$(FCFLAGS_blabla' Makefile.in && exit 1`, `run_make -O -- -n \`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
