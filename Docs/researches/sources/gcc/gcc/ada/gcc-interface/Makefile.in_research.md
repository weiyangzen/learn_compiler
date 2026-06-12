# Research: sources/gcc/gcc/ada/gcc-interface/Makefile.in

## Purpose
Defines the GNU make rules and variables that build the GNAT GCC-interface tools and Ada runtime artifacts from the GCC source tree. Its responsibilities include host-tool compilation in the language subdirectory, runtime library staging, shared-library variants, and installation-path metadata.

## Important APIs/Data Structures
- Key variables: `GNATLIBFLAGS`, `GNATLIBCFLAGS`, `GNATLIBCFLAGS_FOR_C`, `ADA_INCLUDE_DIR`, `ADA_RTL_OBJ_DIR`, `PICFLAG_FOR_TARGET`, `THREAD_KIND`.
- Stamp targets: `../stamp-gnatlib1-$(RTSDIR)`, `../stamp-gnatlib2-$(RTSDIR)`.
- Main targets: `gnatlib`, `gnatlib-shared-default`, `gnatlib-shared-dual`, `gnatlib-shared-win32`, `gnatlib-shared-darwin`, `gnatlib-zcx`.
- Generated file flow for `$(RTSDIR)/s-oscons.ads` via `xoscons`.

## Control Flow
- Early sections establish toolchain variables, source/build directory conventions, and runtime compile flags.
- `gnatlib` first ensures runtime stamps and `s-oscons.ads`, then recursively builds runtime C and Ada objects, archives `libgnat` and `libgnarl`, and touches a completion stamp.
- Shared-library targets rebuild with PIC-related flags and platform-specific linker modes, then create symlinks or PIC archives as needed.
- `gnatlib-zcx` rewrites `system.ads` to force zero-cost exceptions before rebuilding.

## Dependencies
- Requires GNU make plus shell tools (`cp`, `mv`, `ar`, `ranlib`, `mkdir`, etc.).
- Depends on GNAT build tools like `gnatmake`, `gnatbind`, GCC-for-runtime, and generated runtime configuration files.
- Object rules list support files such as `aux-io.c`, `errno.c`, `exit.c`, `expect.c`, and `final.c`.

## Integration Points
- Central build contract between the Ada language front end, runtime (`RTSDIR`), and the surrounding GCC top-level build.
- Produces installation layout values (`adainclude`, `adalib`) used by downstream install targets.
- Bridges generated configuration (`s-oscons.ads`) into runtime compilation.

## Risks
- Highly platform-conditional; small flag changes can break runtime ABI, shared-library loading, or exception model selection.
- Stamp-file sequencing is easy to disturb.
- Some targets intentionally mutate source-like runtime files (`system.ads`) during builds.

## Test/Build Signals
- Primary signal is successful `gnatlib`/shared-runtime builds on each supported platform family.
- Secondary signals include correct generation of `s-oscons.ads`, creation of `libgnat`/`libgnarl`, and functioning installed `adainclude`/`adalib` trees.
