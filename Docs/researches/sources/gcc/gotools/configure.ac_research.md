# Research: sources/gcc/gotools/configure.ac

## Purpose

This file is the handwritten Autoconf input for the `gotools` build configuration. It defines the small set of host, toolchain, and library checks that are later expanded into the much larger generated `configure` script.

## Important APIs/data structures

- Autoconf entry and discovery macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CANONICAL_SYSTEM`, `AC_ARG_PROGRAM`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- GCC/binutils helper macros: `ACX_NONCANONICAL_BUILD`, `ACX_NONCANONICAL_HOST`, `ACX_NONCANONICAL_TARGET`.
- Automake setup and conditionals: `AM_INIT_AUTOMAKE`, `AM_MAINTAINER_MODE`, `AM_CONDITIONAL`.
- Tool detection and substitutions: `AC_PROG_INSTALL`, `AC_PROG_CC`, `AC_PROG_GO`, `AC_SUBST(GOC_FOR_TARGET)`, `AC_SUBST(GCC_FOR_TARGET)`, `AC_SUBST(NET_LIBS)`.
- Feature probes: `AC_CACHE_CHECK`, `AC_CHECK_FUNC`, `AC_CHECK_LIB`, `AC_SEARCH_LIBS`.

## Control flow

The file starts by declaring a placeholder package identity and naming `Makefile.am` as the source anchor. It then computes noncanonical build, host, and target triplets before canonicalization so that it can override Autoconf’s default program-prefix behavior when host and target are effectively the same.

After canonical system setup, Automake and maintainer-mode configuration are enabled, followed by discovery of the install tool, C compiler, and Go compiler. The script explicitly passes through `GOC_FOR_TARGET` and `GCC_FOR_TARGET`, signaling that these are expected to be established by a higher-level configure layer rather than discovered locally.

The gotools-specific capability detection is narrow: it creates a `NATIVE` conditional from `host_alias == target_alias`, runs a cached socket-library probe that checks for `connect`, `accept`, and `gethostbyname`, and stores the resulting linker flags in `NET_LIBS`. It then searches for a library providing `sched_yield` and `nanosleep`, which may pull in `-lrt`, queues `Makefile` for substitution, and terminates with `AC_OUTPUT`.

## Dependencies

- Autoconf and Automake macro availability, including the GCC-specific `ACX_NONCANONICAL_*` macros.
- A C compiler and Go compiler usable enough for probe macros.
- Runtime-linker visibility of networking and timing libraries when present.
- An outer build system that populates `GOC_FOR_TARGET` and `GCC_FOR_TARGET`.

## Integration points

- Generates the `configure` script consumed by users and higher-level build orchestration.
- Exports `NET_LIBS`, `GOC_FOR_TARGET`, and `GCC_FOR_TARGET` into `Makefile`.
- The `NATIVE` Automake conditional is consumed by `Makefile.am` / `Makefile.in`.
- Relies on top-level configure conventions common in GCC trees, especially for canonical triplets and target compilers.

## Risks

- The package name and version are placeholders (`package-unused`, `version-unused`), so consumers should not treat this file as the authoritative metadata source.
- The file assumes top-level configuration will provide target compiler variables; isolated use may leave those substitutions empty.
- Socket detection is intentionally conservative but complicated; mixed `socket`/`nsl` behavior on unusual Unix platforms can still produce edge cases.
- The program-prefix override is subtle and easy to regress if the canonicalization sequence changes.

## Test/build signals

- Regeneration with Autoconf should yield a `configure` script without macro-expansion failures.
- A healthy configure run should substitute `NET_LIBS` and set the `NATIVE` conditional deterministically.
- Link-test results around `connect`, `accept`, `gethostbyname`, `sched_yield`, and `nanosleep` are the main behavioral signals exposed by this file.
- `AC_CONFIG_FILES(Makefile)` means the primary generated artifact to verify is `Makefile`.
