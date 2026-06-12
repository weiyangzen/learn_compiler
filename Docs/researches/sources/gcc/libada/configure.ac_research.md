# Research: sources/gcc/libada/configure.ac

## Purpose
`sources/gcc/libada/configure.ac` is the maintainable Autoconf source for libada configuration. It defines libada-specific configure options, delegates common GCC behaviors to shared M4 macros, and declares the substitutions and output files that become the generated `configure` script and configured `Makefile`.

## Important APIs/Data Structures
- Core Autoconf entry points are `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_PROG_CC`, `AC_PROG_AWK`, `AC_PROG_LN_S`, `AC_CHECK_HEADER`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- Shared GCC M4 APIs included at the top drive most nontrivial policy: `ACX_NONCANONICAL_TARGET`, `GCC_TOPLEV_SUBDIRS`, `GCC_WITH_TOOLEXECLIBDIR`, `AM_ENABLE_MULTILIB`, `GCC_PICFLAG`, `GCC_CHECK_UNWIND_GETIPINFO`, and `GCC_BASE_VER`.
- Key substituted variables are `MAINT`, `toolexecdir`, `toolexeclibdir`, `CFLAGS`, `enable_shared`, `PICFLAG`, `default_gnatlib_target`, `have_getipinfo`, and `have_capability`.
- Important option variables include `enable_version_specific_runtime_libs`, `enable_maintainer_mode`, `with_toolexeclibdir`, and `enable_shared`.

## Control Flow
- The file starts by including GCC-owned M4 helpers for target naming, multilib handling, PIC policy, install-directory policy, and unwind probing.
- Canonical build/host/target triplets are computed first, then `target_alias` is defaulted from `host_alias`, `ACX_NONCANONICAL_TARGET` derives directory-safe target names, and `GCC_TOPLEV_SUBDIRS` computes build/host subdirectory metadata.
- `--enable-version-specific-runtime-libs` is validated as a strict yes/no option and defaults to `yes`.
- A minimal maintainer-mode option toggles the `MAINT` substitution token so makefile rules can hide or expose regeneration steps.
- `GCC_WITH_TOOLEXECLIBDIR` and `AM_ENABLE_MULTILIB` prepare runtime install layout. A shell `case` block then computes `toolexecdir` and `toolexeclibdir`, with separate branches for version-specific installs, cross-host installs, and native installs. The non-versioned path may be further adjusted by `$CC -print-multi-os-directory`.
- Compiler setup intentionally de-preciouses `CC` around `AC_PROG_CC` so multilib-adjusted compiler values are used. `CFLAGS` is then explicitly re-substituted.
- Shared library selection parses `--enable-shared` in both boolean and package-list forms, enabling shared output when `ada` or `libada` appears in the list.
- `GCC_PICFLAG` determines the target-appropriate PIC option and exports it for downstream make logic.
- Tool detection runs `AC_PROG_AWK` and `AC_PROG_LN_S`.
- The default runtime target is chosen as `gnatlib-shared` or `gnatlib` based on `enable_shared`.
- `GCC_CHECK_UNWIND_GETIPINFO` determines whether `_Unwind_GetIPInfo` is available and maps that to `have_getipinfo=-DHAVE_GETIPINFO` when true.
- `AC_CHECK_HEADER([sys/capability.h], ...)` sets `have_capability=-DHAVE_CAPABILITY` when the header exists.
- `GCC_BASE_VER` computes the GCC version used in install paths, and `AC_CONFIG_FILES([Makefile])` plus `AC_OUTPUT` emit the configured output.

## Dependencies
- Depends on Autoconf and the GCC-specific M4 includes in `../config`.
- Requires `Makefile.in` as the source template referenced by `AC_CONFIG_SRCDIR` and `AC_CONFIG_FILES`.
- Assumes a target-aware C compiler is available during configure to answer multilib directory queries.
- Inherits behavior from shared GCC macros, so some effective logic lives outside this file.

## Integration Points
- Regenerates `sources/gcc/libada/configure`, which is what the build actually executes.
- Coordinates with libada makefiles through substituted variables like `PICFLAG`, `default_gnatlib_target`, `toolexeclibdir`, and feature defines exported as command-line fragments.
- Hooks into GCC-wide install conventions through `GCC_WITH_TOOLEXECLIBDIR`, `AM_ENABLE_MULTILIB`, and `GCC_BASE_VER`.
- Aligns libada with GCC-wide unwind and capability feature detection, ensuring the runtime matches the surrounding compiler configuration.

## Risks
- Because key behavior is delegated to external GCC M4 macros, local changes can have non-obvious cross-component effects.
- The deliberate override of Autoconf's “precious” `CC` behavior is subtle; removing it can break multilib correctness without obvious configure-time failure.
- The `--enable-shared` parsing accepts package lists as well as booleans, so changes to that logic can regress top-level GCC configuration flows.
- Installation-directory computation is tightly coupled to GCC runtime layout conventions; errors here can place the Ada runtime where the compiler driver will not find it.

## Test/Build Signals
- `AC_CONFIG_FILES([Makefile])` is the explicit signal that successful configuration should produce a libada `Makefile`.
- `default_gnatlib_target` shows whether configure expects the build to produce a shared or static-default Ada runtime.
- `have_getipinfo` and `have_capability` are direct compile-flag signals consumed downstream.
- The use of `GCC_BASE_VER` and multilib macros indicates this configure path is expected to participate in GCC's versioned, multilib-aware install tree.
