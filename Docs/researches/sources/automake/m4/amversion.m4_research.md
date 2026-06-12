# Research: sources/automake/m4/amversion.m4

## Purpose
This generated macro file encodes Automake's current API version and traces the Autoconf version seen during aclocal processing. It is a version-alignment sentinel used by `AM_INIT_AUTOMAKE`.

## Important APIs/Data Structures
- `AM_AUTOMAKE_VERSION(VERSION)` records `am__api_version` and rejects direct misuse.
- `_AM_AUTOCONF_VERSION` is a private `m4_define` used so aclocal can trace the Autoconf version cleanly.
- `AM_SET_CURRENT_AUTOMAKE_VERSION` expands both version markers and is `AC_REQUIRE`d by `AM_INIT_AUTOMAKE`.

## Control Flow
- `AM_AUTOMAKE_VERSION` sets `am__api_version='1.18'` and throws `AC_FATAL` unless called with the exact generated version token.
- `AM_SET_CURRENT_AUTOMAKE_VERSION` invokes `AM_AUTOMAKE_VERSION`, ensures `AC_AUTOCONF_VERSION` exists, then records the current Autoconf version through `_AM_AUTOCONF_VERSION`.
- There is no shell-time logic; everything happens at M4 expansion time.

## Dependencies
- Consumed by Autoconf/aclocal tracing infrastructure.
- Generated from `amversion.in`, with the build rule living in `sources/automake/m4/local.mk`.
- Referenced by `m4/init.m4`.

## Integration Points
- `AM_INIT_AUTOMAKE` in `m4/init.m4` `AC_REQUIRE`s `AM_SET_CURRENT_AUTOMAKE_VERSION`.
- `m4/local.mk` rebuilds this file from `configure.ac` and `amversion.in`.
- Aclocal uses the traced macros to verify macro-set compatibility.

## Risks
- Manual edits are explicitly unsupported; version skew here would cause confusing aclocal or configure diagnostics.
- The exact version constants are part of the Automake/Autoconf compatibility contract.
- Because it is generated, stale rebuild logic can leave the macro set inconsistent with the source tree.

## Test/Build Signals
- The build signal is whether `AM_INIT_AUTOMAKE` traces and version checks succeed during autoreconf/configure generation.
- `m4/local.mk` contains the concrete regeneration rule for this file.
- Misuse is surfaced through `AC_FATAL`, making failures immediate at configure-generation time.
