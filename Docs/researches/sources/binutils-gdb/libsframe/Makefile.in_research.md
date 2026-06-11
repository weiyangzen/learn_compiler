# Research: sources/binutils-gdb/libsframe/Makefile.in

Source group: `group-000528-c6e1d98ffbd5`
Grouped report: `Docs/researches/groups/group-000528-c6e1d98ffbd5_research.md`

## `sources/binutils-gdb/libsframe/Makefile.in`

Purpose: generated Automake build script for `libsframe`, its installed headers, generated docs, distribution packaging, and the Dejagnu-backed test executables. It is the concrete build contract after `configure` substitution.

Important symbols/configuration:
- `lib_LTLIBRARIES` vs `noinst_LTLIBRARIES`: `libsframe.la` is either installed or kept local depending on `INSTALL_LIBBFD_TRUE/FALSE`.
- `libsframe_la_SOURCES = sframe.c sframe-dump.c sframe-error.c`: defines the whole library build surface visible here.
- `AM_CPPFLAGS = -I$(srcdir)/../include -I$(srcdir)/../libctf`: library code depends on shared binutils headers and specifically `libctf` headers for `swap.h`.
- `libsframe_version_info` reads `libtool-version`; `libsframe_version_script` points at `libsframe.ver` with GNU/Solaris linker variants. ABI/export policy is controlled here.
- `include_HEADERS = $(INCDIR)/sframe.h $(INCDIR)/sframe-api.h` when installation is enabled.
- Test binaries are gated by `HAVE_COMPAT_DEJAGNU_TRUE`; each test links `$(top_builddir)/libsframe.la` and uses `testsuite_CPPFLAGS = -I$(srcdir)/testsuite -I$(srcdir)/../include`.
- `BUILD_INFO_TRUE` gates Texinfo outputs (`info`, `pdf`, `html`, `dvi`) from `doc/sframe-spec.texi`.

Dependencies:
- Autotools/libtool stack: `configure`, `config.status`, `depcomp`, `ltmain.sh`, `libtool`.
- Shared binutils macro/config inputs via `../config/*.m4`, `../bfd/acinclude.m4`.
- Runtime test harness: `expect`, `runtest`, `site.exp`.
- Docs toolchain: `makeinfo`, `texi2dvi`, `dvips`.

Integration role:
- Sits at the boundary between `configure` results and actual compilation/install/test flows.
- Encodes ABI-sensitive linker behavior for `libsframe`.
- Wires library consumers/tests to shared include trees rather than local-only headers, which matters for consistency with the broader binutils-gdb source layout.

Risks:
- Generated file: direct edits are fragile unless mirrored in `Makefile.am` or other autotools inputs.
- Export control depends on linker support macros; unsupported version-script behavior could silently widen or alter symbol visibility.
- Tests are conditionally absent when compat Dejagnu support is unavailable, reducing validation coverage.
- Docs are conditionally built with a workaround comment noting Automake limitations around conditional info generation.

Study notes:
- For ABI questions, inspect `libsframe.ver` and `libtool-version` next; this file only shows where they are applied.
- For feature/test coverage, the named test executables identify three functional areas: decode, encode, and find.
- `check-DEJAGNU` injects include paths and `COMPAT_DEJAGNU`, so configure-time environment materially affects test behavior.
