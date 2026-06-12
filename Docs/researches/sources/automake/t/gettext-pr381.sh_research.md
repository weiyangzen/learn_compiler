# Research: sources/automake/t/gettext-pr381.sh

## Purpose
Automake gettext support: regression check for PR/381: 'SUBDIRS = po intl' must not be required if 'po/' doesn't exist.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_GNU_GETTEXT([external])`, `AC_OUTPUT`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_GNU_GETTEXT([external]); AC_OUTPUT.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `test ! -d po # Sanity check.`, `AUTOMAKE_fails`, `grep '^configure\.ac:.*AM_GNU_GETTEXT used but SUBDIRS not defined' stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'gettext'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -d po # Sanity check.`, `AUTOMAKE_fails`, `grep '^configure\.ac:.*AM_GNU_GETTEXT used but SUBDIRS not defined' stderr`.
