# Research: sources/gcc/libga68/configure.ac

## Purpose
This `configure.ac` drives Autoconf/Automake setup for `libga68`, the GNU Algol 68 runtime. It decides installation paths, multilib behavior, tool discovery, symbol versioning support, and whether the runtime should be built against the Boehm garbage collector.

## Important APIs/Data Structures
The file is macro-driven rather than API-driven. Key macros are `AM_ENABLE_MULTILIB`, `GCC_NO_EXECUTABLES`, `AC_PROG_A68`, `LT_INIT`, `GCC_CHECK_ATTRIBUTE_VISIBILITY`, and the custom `AC_PROG_A68` support loaded from `m4/autoconf.m4`. Key substituted variables include `slibdir`, `toolexecdir`, `toolexeclibdir`, `LIBGA68_GCFLAGS`, `LIBGA68_BOEHM_GC_INCLUDES`, `LIBGA68_BOEHM_GC_LIBS`, and `SPEC_LIBGA68_DEPS`.

## Control Flow
Configuration starts by canonicalizing host/target/build triplets and enabling multilib-aware GCC configuration. It then computes install directories, probes for C, assembler, and Algol 68 toolchains, initializes libtool, and tests for hidden visibility and symbol versioning. The second half is dominated by the GC decision tree: parse `--enable-algol68-gc` and `--with-target-bdw-gc*`, resolve multilib-specific include/lib directories, optionally link/run-test `gc/gc.h` support, and finally synthesize preprocessor and link flags. Darwin gets an extra unresolved `___algol68_main` linker allowance and may force static `libgc.a`.

## Dependencies
It depends on GCC toplevel configure macros, libtool, Autoconf, Automake, the custom Algol 68 language macro file, and optionally installed `bdw-gc`. Runtime detection of symbol versioning assumes GNU or Solaris linker semantics.

## Integration Points
The generated `Makefile` and `libga68.spec` consume the substituted variables. `ga68-alloc.c` changes behavior based on `LIBGA68_WITH_GC`, which is enabled here through `LIBGA68_GCFLAGS`. The file also integrates with GCC multilib install layout and compiler-versioned runtime directories.

## Risks
The GC path handling is complex and multilib-sensitive, so mis-specified `--with-target-bdw-gc*` values can silently target the wrong variant or hard-fail configuration. Cross builds deliberately treat the Boehm run test as unavailable, which biases toward disabling GC unless a `.la` file or explicit paths are provided.

## Test/Build Signals
Build success depends on `autoreconf` generating a working `configure`, `AC_PROG_A68` finding `ga68`, and linker probes passing for shared-library symbol versioning. Positive signals are populated `LIBGA68_*` substitutions and a generated `Makefile`/`libga68.spec`; negative signals are explicit `AC_MSG_ERROR` exits for inconsistent GC flags or missing recent `bdw-gc`.
