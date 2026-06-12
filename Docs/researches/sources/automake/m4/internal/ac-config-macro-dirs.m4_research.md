# Research: sources/automake/m4/internal/ac-config-macro-dirs.m4

## Purpose
This internal compatibility macro backfills `AC_CONFIG_MACRO_DIRS` support for older Autoconf versions so Automake and aclocal can still reason about macro directories.

## Important APIs/Data Structures
- It conditionally defines either `_AM_CONFIG_MACRO_DIRS` or `AC_CONFIG_MACRO_DIRS` depending on whether the latter already exists.
- The body is intentionally minimal; the value lies in macro-name compatibility.

## Control Flow
- At M4 expansion time, `m4_ifndef([AC_CONFIG_MACRO_DIRS], ...)` chooses whether to define a compatibility wrapper.
- If Autoconf already provides the macro, Automake defines `AC_CONFIG_MACRO_DIRS` in terms of `_AM_CONFIG_MACRO_DIRS($@)`.
- There is no shell-time execution.

## Dependencies
- Depends on M4 conditional-definition facilities and on aclocal's fallback expectations.
- The comments note it must stay in sync with `$ac_config_macro_dirs_fallback` in `aclocal.in`.
- Installed under the internal Automake macro directory by `m4/local.mk`.

## Integration Points
- Used internally by Automake/aclocal compatibility logic rather than by typical project `configure.ac` authors.
- Bridges newer configure syntax onto older Autoconf installations.
- `m4/local.mk` installs it to `$(automake_acdir)/internal`.

## Risks
- Sync drift with aclocal's fallback logic is the main documented risk.
- Because it is an internal compatibility layer, breakage can appear only on older toolchains and be easy to miss in modern testing.
- Planned removal once newer Autoconf is assumed means transitional behavior must remain stable until that cutoff.

## Test/Build Signals
- The signal is successful aclocal/autoreconf processing of projects using `AC_CONFIG_MACRO_DIRS` on older Autoconf stacks.
- There are no direct runtime outputs or substitutions.
- Compatibility failures would surface as missing-macro errors during macro tracing or configure generation.
