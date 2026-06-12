# Research: sources/gcc/gnattools/configure.ac

## Purpose
`sources/gcc/gnattools/configure.ac` is the authoritative Autoconf source for the `gnattools` sub-build. It defines the options, probes, target-specific substitutions, and native-versus-cross selection policy that are later compiled into the generated `configure` script.

## Important APIs/data structures
- Core Autoconf macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_ARG_ENABLE`, `AC_PROG_INSTALL`, `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_PROG_LN_S`, `AC_PROG_CC`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- GCC-specific macros included from `../config`: `ACX_PROG_GNAT` and `ACX_NONCANONICAL_TARGET`.
- Key substituted variables are `MAINT`, `TOOLS_TARGET_PAIRS`, `EXTRA_GNATTOOLS`, `ADA_CFLAGS`, `warn_cflags`, `PICFLAG`, `LD_PICFLAG`, and `default_gnattools_target`.
- The main decision table is the shell `case "${target}"` that maps target triplets to alternate Ada source pairings and extra executables.

## Control flow
- The script starts by loading GCC-local M4 helpers from `../config/acx.m4` and `../config/override.m4`, then anchors configuration on `Makefile.in`.
- It exposes a limited `--enable-maintainer-mode` switch that only controls the `MAINT` substitution token rather than invoking full Automake maintainer machinery.
- Basic tool discovery follows: install program detection, canonical build/host/target triplets, GNAT discovery, noncanonical target naming, and symbolic-link support.
- Default target-dependent values are initialized empty, then populated by a `case "${target}"` statement. Most supported targets replace `indepsw.adb` with a platform-specific implementation, while Windows-like targets also add `../../gnatdll$(exeext)` to `EXTRA_GNATTOOLS`.
- User or toplevel-provided `ADA_CFLAGS` are propagated unchanged.
- `AC_PROG_CC` probes the host C compiler and derives `warn_cflags` only when GCC is detected, delegating the actual warning flag contents to `$(GCC_WARN_CFLAGS)` in the make layer.
- Two hardening options follow: `--enable-host-pie` toggles compile/link PIE flags, and `--enable-host-bind-now` appends `-Wl,-z,now` to the link flags.
- The most important policy block computes `default_gnattools_target`. It selects `gnattools-native` only if the build is non-cross and the build, host, and target triplets all align; otherwise it uses `gnattools-cross`, with a special override for `x86_64-*abi32` non-bootstrap builds.
- The script ends by declaring `Makefile` as the only generated output and calling `AC_OUTPUT`.

## Dependencies
- Depends on Autoconf plus GCC’s local macro library in `../config/acx.m4` and `../config/override.m4`.
- Requires `Makefile.in` to exist so `AC_CONFIG_SRCDIR` and `AC_CONFIG_FILES` have a stable input template.
- Assumes the toplevel GCC build passes or makes available variables such as `ADA_CFLAGS`, `enable_bootstrap`, and C compiler settings.
- Relies on GNAT availability via `ACX_PROG_GNAT`, making Ada toolchain discovery part of configuration rather than only build time.

## Integration points
- This file generates `sources/gcc/gnattools/configure`, so it is the durable place for behavior changes.
- The `TOOLS_TARGET_PAIRS` and `EXTRA_GNATTOOLS` substitutions directly shape the local make logic and therefore the concrete contents of the `gnattools` build.
- The native/cross selection is explicitly coupled to `../gcc/ada/gcc-interface/config-lang.in`, so changes here must remain synchronized with GCC Ada frontend expectations.
- The hardening flags and warning settings integrate with the surrounding GCC host-build conventions rather than inventing local compiler policy.

## Risks
- The native-versus-cross test is semantically dense. A seemingly small change can make the build try to execute tools that are not runnable in the current build/host/target arrangement.
- Target globbing is easy to under-specify or over-match, especially for platform families that share naming fragments.
- `warn_cflags` is intentionally derived from the toplevel-selected `CC`; misunderstanding that can produce confusing discrepancies between configure-time and build-time compilers.
- As with any M4 file, quoting mistakes or macro-order changes can produce failures only after regeneration, making review harder than in ordinary shell code.

## Test/build signals
- `AC_CONFIG_SRCDIR([Makefile.in])` and `AC_CONFIG_FILES([Makefile])` identify the expected configure input/output pair.
- The presence of `ACX_PROG_GNAT` is a strong signal that successful configuration depends on Ada toolchain detection, not just C compiler availability.
- `AC_SUBST([default_gnattools_target])` shows that the native/cross decision is intentionally surfaced to the generated makefile rather than hidden inside configure.
- The final `AC_OUTPUT` indicates there are no extra generated headers or side artifacts in this subdirectory beyond `Makefile`.
