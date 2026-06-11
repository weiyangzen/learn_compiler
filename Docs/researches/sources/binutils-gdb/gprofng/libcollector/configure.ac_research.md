# Research: sources/binutils-gdb/gprofng/libcollector/configure.ac

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/configure.ac`
Purpose: Autoconf entrypoint for building `gprofng/libcollector` as a shared libtool-managed component.

Important symbols/configuration:
- `AC_INIT([gprofng], [BFD_VERSION])` ties versioning to `../../bfd/version.m4`.
- `AC_CONFIG_MACRO_DIRS([../../config ../..])`, `AC_CONFIG_AUX_DIR(../..)` reuse top-level binutils-gdb autotools machinery.
- `LT_INIT`, `AC_ENABLE_SHARED`, `AC_DISABLE_STATIC` make this library shared-only.
- Warning path: if `enable_shared != yes`, configure emits that profiling will be unavailable.
- `ACX_PROG_CC_WARNING_OPTS([-Wno-nonnull-compare], [GPROFNG_NO_NONNULL_COMPARE_CFLAGS])` detects a compiler flag and exports it for makefiles.
- Generates `Makefile` and `lib-config.h` from `../common/lib-config.h.in`.

Dependencies:
- Autoconf/Automake/Libtool.
- Top-level binutils config macros and version metadata.
- C and C++ compilers are both required.

Integration role:
- Controls whether `libcollector` can be built in a form usable for runtime interposition/profiling.
- Header generation likely feeds ABI/feature selection into the C sources below.

Risks:
- Shared-library requirement is hard: static-only builds explicitly lose profiling capability.
- Compiler-warning suppression is conditional; behavior may differ across toolchains.

Study notes:
- This file establishes that the rest of the subtree expects dynamic loading/interposition semantics, not static linking.
- `AC_CONFIG_SRCDIR(libcol_util.c)` anchors the package to this directory’s collector sources.
