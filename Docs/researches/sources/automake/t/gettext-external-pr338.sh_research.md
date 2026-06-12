# Research: sources/automake/t/gettext-external-pr338.sh

## Purpose
Check gettext 'external' support. PR/338, reported by Charles Wilson.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_GNU_GETTEXT([external])`, `AC_OUTPUT`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_GNU_GETTEXT([external]); AC_OUTPUT.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE -n distcheck | grep 'with-included-gettext' && exit 1`.
- The script decides success or failure through assertions like `AUTOMAKE_fails --add-missing`, `grep 'AM_GNU_GETTEXT.*SUBDIRS' stderr`, `grep 'AM_GNU_GETTEXT.*po' stderr`, `grep 'with-included-gettext' Makefile.in && exit 1`, `$MAKE -n distcheck | grep 'with-included-gettext' && exit 1`, `grep 'intl.*AM_GNU_GETTEXT' stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'gettext'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails --add-missing`, `grep 'AM_GNU_GETTEXT.*SUBDIRS' stderr`, `grep 'AM_GNU_GETTEXT.*po' stderr`, `grep 'with-included-gettext' Makefile.in && exit 1`, `$MAKE -n distcheck | grep 'with-included-gettext' && exit 1`, `grep 'intl.*AM_GNU_GETTEXT' stderr`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
