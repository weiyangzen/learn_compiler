# Research: sources/binutils-gdb/gprofng/configure.ac

Source group: `group-000458-969f23c9a025`
Grouped report: `Docs/researches/groups/group-000458-969f23c9a025_research.md`

## `sources/binutils-gdb/gprofng/configure.ac`
Purpose: top-level Autoconf input for `gprofng`. It defines toolchain checks, feature toggles, target gating, optional Java profiling support, test/doc build conditions, and generated outputs (`Makefile`s and `config.h`).

Important symbols/configuration:
- `AC_INIT([gprofng], [BFD_VERSION])` pulls version from `../bfd/version.m4`.
- `GPROFNG_LIBADD` switches between `../../libiberty` and `../../libiberty/pic` based on shared-library mode, although `AC_DISABLE_SHARED` makes shared builds off by default.
- Warning-related vars: `gprofng_cflags`, `nolto_cflags`, `GPROFNG_NO_SWITCH_CFLAGS`; LTO is explicitly disabled with `-fno-lto` due to `PR32092`.
- Host gating sets `build_src` and `build_collector` only for Linux on `x86_64`, `i?86`, `aarch64`, and `riscv*`.
- `AC_ARG_ENABLE(gprofng-tools, ...)` can disable `src` even on supported hosts.
- Java profiling is controlled by `enable_gprofng_jp`, `jdk_inc`, `GPROFNG_BROKEN_JAVAC`, and `AC_DEFINE(GPROFNG_JAVA_PROFILING, 1, ...)`.
- libc detection preprocesses a generated `dummy.c` and defines `__MUSL_LIBC` when heuristics identify musl.
- `TCL_TRY` test conditional requires supported Tcl `try`, native build, and both `build_src`/`build_collector`.
- Docs require non-cross builds and `makeinfo >= 6.5`.

Dependencies:
- Autoconf/Automake/Libtool macros, `gl_PROG_BISON`, `AX_PTHREAD`, `AM_ZLIB`, GCC `enable.m4` helpers.
- External tools: `javac`, `java`, `expect`, `makeinfo`, `bash`, linker with `--as-needed` probing.
- Optional subdir integration: `libcollector`.

Integration role:
- Central build contract for the `gprofng` subtree.
- Decides whether collector/runtime pieces and CLI tools are even compiled.
- Exports substituted vars consumed by downstream `Makefile.am` / `Makefile.in`.

Risks:
- JDK discovery is Linux-specific (`include/linux`) and shell-heuristic-heavy (`readlink -f`, `dirname`), so nonstandard JDK layouts may silently disable Java profiling.
- Musl detection is heuristic and may misclassify uncommon libc/header environments.
- `build_man` is initialized `false` and never set `true` here, so `BUILD_MAN` appears permanently off in this file view.
- Cross builds lose docs and some tests by construction.

Study notes:
- Good file to map build-time feature flags to generated `config.h`.
- The supported-host case block is the clearest entry for understanding why `gprofng` features differ by architecture/platform.
