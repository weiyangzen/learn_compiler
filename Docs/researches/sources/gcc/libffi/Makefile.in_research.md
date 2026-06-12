# Research: sources/gcc/libffi/Makefile.in

## Purpose
`Makefile.in` is the generated Automake template for building, installing, documenting, and cleaning the `libffi` subtree inside GCC. `configure` substitutes toolchain and feature variables into this file to produce the concrete `Makefile`, which then orchestrates both the core `libffi` libraries and selected subdirectories.

## Important APIs/Data Structures
- Build products are declared through Automake variables: `toolexeclib_LTLIBRARIES = libffi.la`, `noinst_LTLIBRARIES = libffi_convenience.la`, and `pkgconfig_DATA = libffi.pc` (`sources/gcc/libffi/Makefile.in:539-541`).
- Core source inventory lives in `libffi_la_SOURCES`, while architecture-specific optional sources are aggregated in `EXTRA_libffi_la_SOURCES`; this separates always-built frontend code from target-selected backend code (`sources/gcc/libffi/Makefile.in:542-596`).
- `noinst_HEADERS` is effectively the architecture header manifest for the build, covering per-target `ffitarget.h` and related internals (`sources/gcc/libffi/Makefile.in:544-565`).
- Link behavior is parameterized by `libffi_version_script`, `libffi_version_dep`, `libffi_version_info`, and `libffi_la_LDFLAGS`, allowing configure-time symbol-versioning decisions to reach the final shared library link (`sources/gcc/libffi/Makefile.in:606-618`).
- Recursive execution state is funneled through `AM_MAKEFLAGS` and `FLAGS_TO_PASS`, which explicitly preserve tool and flag variables for sub-makes and multilib invocations (`sources/gcc/libffi/Makefile.in:496-537`).

## Control Flow
- The default structure is Automake-generated, but the hand-authored section starts around `AUTOMAKE_OPTIONS` and defines the project-specific targets and variable wiring (`sources/gcc/libffi/Makefile.in:458-618`).
- A normal build installs recursion through overridden `all-recursive` and `install-recursive` targets, which are redirected to `all-multi` and `install-multi` rather than plain subdirectory recursion (`sources/gcc/libffi/Makefile.in:642-656`).
- Multilib dispatch is handled by `$(MULTIDO)` and `$(MULTICLEAN)` with `DO=... multi-do` / `multi-clean`, so one top-level target fans out across configured multilib variants (`sources/gcc/libffi/Makefile.in:653-664`).
- Documentation generation is conditional: `STAMP_BUILD_INFO` is empty or `stamp-build-info` depending on configure results, `doc/libffi.info` depends on it, and `stamp-geninsrc` optionally copies the generated info file back into the source tree (`sources/gcc/libffi/Makefile.in:485-493`, `sources/gcc/libffi/Makefile.in:621-631`).
- Symbol version map generation is likewise conditional. GNU-style builds preprocess `libffi.map.in` into `libffi.map`, while Sun-style builds derive `libffi.map-sun` with `make_sunver.pl` and object metadata (`sources/gcc/libffi/Makefile.in:606-611`, `sources/gcc/libffi/Makefile.in:632-640`).
- Final behavior can be overridden by target fragments via `-include $(tmake_file)`, which is the last-stage escape hatch for platform-specific build adjustments (`sources/gcc/libffi/Makefile.in:677-678`).

## Dependencies
- This file depends on Autoconf/Automake substitution variables such as `CC`, `LIBTOOL`, `MAKEINFO`, `TARGET_OBJ`, `CET_FLAGS`, and the many `@...@` placeholders emitted by `configure` (`sources/gcc/libffi/Makefile.in:311-457`).
- It assumes helper scripts and metadata from adjacent GCC directories, including `../libtool-ldflags`, `../contrib/make_sunver.pl`, `../depcomp`, `../mkinstalldirs`, and documentation assets under `../gcc/doc/include` (`sources/gcc/libffi/Makefile.in:122`, `sources/gcc/libffi/Makefile.in:191`, `sources/gcc/libffi/Makefile.in:480-483`, `sources/gcc/libffi/Makefile.in:604`, `sources/gcc/libffi/Makefile.in:632-635`).
- Recursive build support depends on `MULTIDO`, `MULTICLEAN`, and `tmake_file`, which are not defined in this file but are injected from the surrounding GCC build system (`sources/gcc/libffi/Makefile.in:653-678`).

## Integration Points
- `SUBDIRS = include testsuite man` connects the generated build to headers, tests, and manual pages while leaving the main library logic in the current directory (`sources/gcc/libffi/Makefile.in:460`).
- Configure-time conditionals from `acinclude.m4` feed directly into this file through symbols like `LIBFFI_BUILD_VERSIONED_SHLIB_*`, `GENINSRC_*`, and `BUILD_DOCS_*`, changing target availability and linker flags without editing the make rules (`sources/gcc/libffi/Makefile.in:485-492`, `sources/gcc/libffi/Makefile.in:606-611`).
- Packaging integration is exposed through `libffi.pc`, the installed shared library under `toolexeclibdir`, and generated Texinfo output for info/html/pdf/ps installation paths (`sources/gcc/libffi/Makefile.in:153-155`, `sources/gcc/libffi/Makefile.in:254-279`, `sources/gcc/libffi/Makefile.in:539-541`).
- GCC target overrides can append or replace behavior through the included `tmake_file`, making this makefile a mid-layer between generic libffi rules and target-specific GCC policies (`sources/gcc/libffi/Makefile.in:677-678`).

## Risks
- Because this file is generated from Automake, direct edits are fragile and likely to be lost on regeneration; real source-of-truth changes belong in `Makefile.am`, configure macros, or included GCC fragments.
- The file contains two `all-local` definitions: the later multilib-oriented definition supersedes the earlier documentation-copy one in GNU make semantics, which can obscure whether `stamp-geninsrc` ever runs in practice without target overrides (`sources/gcc/libffi/Makefile.in:621-625`, `sources/gcc/libffi/Makefile.in:669-675`).
- Documentation targets depend on `makeinfo` capability checks and optional source-tree copying; stale or missing doc artifacts are possible if the builder lacks the expected Texinfo toolchain (`sources/gcc/libffi/Makefile.in:489-494`, `sources/gcc/libffi/Makefile.in:627-631`).
- Multilib execution relies on external `MULTIDO`/`MULTICLEAN` behavior and explicit flag forwarding; if the surrounding GCC machinery changes its variable contract, libffi builds can fail in ways that are not local to this directory (`sources/gcc/libffi/Makefile.in:496-537`, `sources/gcc/libffi/Makefile.in:653-664`).
- Symbol versioning paths are split across GNU and Sun linkers. A mismatch between configure detection and actual linker behavior can surface late as link-time failures or incorrectly versioned exports (`sources/gcc/libffi/Makefile.in:606-618`, `sources/gcc/libffi/Makefile.in:632-640`).

## Test/Build Signals
- Successful configuration is signaled by a populated `Makefile` with substituted tool variables and conditionals rather than raw `@...@` placeholders.
- Successful library build should produce `libffi.la`, `libffi_convenience.la`, and target-selected object files from `TARGET_OBJ` and `EXTRA_libffi_la_SOURCES` (`sources/gcc/libffi/Makefile.in:539-618`).
- If docs are enabled, `stamp-build-info` and `doc/libffi.info` are generated; if `GENINSRC` is enabled, `stamp-geninsrc` also copies the info file into the source tree (`sources/gcc/libffi/Makefile.in:485-493`, `sources/gcc/libffi/Makefile.in:621-631`).
- If symbol versioning is enabled, either `libffi.map` or `libffi.map-sun` must be generated before the final shared library link (`sources/gcc/libffi/Makefile.in:606-611`, `sources/gcc/libffi/Makefile.in:632-640`).
