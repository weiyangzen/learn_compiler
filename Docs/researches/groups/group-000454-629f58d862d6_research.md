## `sources/binutils-gdb/gprofng/aclocal.m4`
Generated `aclocal` macro bundle for the `gprofng` Autotools build. Its purpose is to provide the M4/Autoconf and Automake machinery used by `configure.ac` to probe toolchain behavior, synthesize `configure`, and populate `Makefile` variables and conditionals.

Important symbols/configuration:
- `AM_INIT_AUTOMAKE`, `AM_SET_CURRENT_AUTOMAKE_VERSION`, `AM_AUTOMAKE_VERSION`: lock the file to Automake `1.15.1` and warn if Autoconf is not `2.69`.
- `AM_PROG_AR`, `_AM_PROG_CC_C_O`, `_AM_DEPENDENCIES`, `AM_DEP_TRACK`, `AM_OUTPUT_DEPENDENCY_COMMANDS`: detect compiler/archiver semantics, dependency-file generation mode, and install wrapper scripts like `ar-lib` or `compile` when native tools are insufficient.
- `AM_SANITY_CHECK`, `AM_MAKE_INCLUDE`, `AM_SILENT_RULES`, `AM_PROG_INSTALL_STRIP`, `_AM_PROG_TAR`: configure portability behavior around `rm`, `make` include syntax, verbosity, stripping in cross builds, and tar format support.
- `AM_CONDITIONAL`, `AM_MAINTAINER_MODE`, `_AC_AM_CONFIG_HEADER_HOOK`: expose build-time conditionals, maintainer-only rules, and stamp-header handling.

Dependencies and integration role:
- Pulls in external macro files at the end: `../config/clang-plugin.m4`, `depstand.m4`, `gcc-plugin.m4`, `lead-dot.m4`, `override.m4`, Libtool macros, and local `acinclude.m4`.
- Assumes Autoconf/Automake helper scripts such as `ar-lib`, `depcomp`, `compile`, `missing`, and `install-sh` exist in the configured aux dir.
- Sits entirely on the build-generation path; it does not affect runtime behavior directly, but it determines which preprocessor defines, variables, and generated files the rest of gprofng sees.

Risks:
- It is generated code pinned to older Autotools versions; regenerating with newer tools can change macro expansion and portability behavior.
- Several probes rewrite `CC` or `AR` to wrapper scripts, which can surprise downstream build/debug workflows.
- Absolute aux-dir expansion (`AM_AUX_DIR_EXPAND`) reduces relocatability of configured trees.
- Platform-specific shell/tool assumptions are embedded throughout (`rm`, `ls -t`, `make`, tar variants).

Study notes:
- Treat this as authoritative build bootstrap metadata, not hand-maintained logic.
- The most gprofng-specific content visible here is the `m4_include(...)` set near the bottom; that is where project-specific feature checks likely originate.

## `sources/binutils-gdb/gprofng/common/cc_libcollector.h`
Small shared ABI-facing header for collector-control and `libcollector` code. It defines synchronization-tracing scope flags and process-following policy values that must stay consistent across components.

Important symbols/configuration:
- `SYNCSCOPE_NATIVE` and `SYNCSCOPE_JAVA`: bitmask flags selecting native and Java synchronization tracing.
- `Follow_type` enum:
  - `FOLLOW_NONE = 0x0`
  - `FOLLOW_EXEC = 0x1`
  - `FOLLOW_FORK = 0x2`
  - `FOLLOW_ON = 0x3`
  - `FOLLOW_COMBO = 0x4`
  - `FOLLOW_ALL = 0x7`

Dependencies and integration role:
- Comment states it is shared by “collector control class and libcollector and its modules” and included by `collctrl.h`.
- No external includes; the file is intentionally minimal to keep shared constants stable and easy to consume across C/C++ boundaries.

Risks:
- The enum values appear protocol-like rather than purely local; changing numeric assignments would likely break control/collector interoperability.
- `FOLLOW_ON = 0x3` is the OR of `EXEC` and `FORK`, while `FOLLOW_ALL = 0x7` also includes `FOLLOW_COMBO`; callers may treat these as bitmasks rather than mutually exclusive enum variants.
- Header guard comment says changes should follow a procedure described in `collctrl.h`, which signals compatibility sensitivity.

Study notes:
- Read this as shared configuration vocabulary for process-follow and sync tracing.
- The mixed “enum as bitset” pattern is worth tracking in call sites, because misuse as a plain enum could hide combinational semantics.

## `sources/binutils-gdb/gprofng/common/config.h.in`
`autoheader` template for the generated `config.h` used by the common gprofng code. It centralizes compile-time feature detection and platform-extension toggles emitted by `configure`.

Important symbols/configuration:
- Feature toggles: `DEBUG`, `GPROFNG_JAVA_PROFILING`, `__MUSL_LIBC`.
- Header/function probes: `HAVE_ASM_HWPROBE_H`, `HAVE_CLOCK_GETTIME`, `HAVE_DLFCN_H`, `HAVE_PTHREAD`, `HAVE_PTHREAD_PRIO_INHERIT`, `HAVE_STRSIGNAL`, standard header presence macros.
- Package metadata: `PACKAGE`, `PACKAGE_NAME`, `PACKAGE_VERSION`, `PACKAGE_STRING`, `PACKAGE_URL`, `VERSION`, `LT_OBJDIR`.
- Threading/platform compatibility: `PTHREAD_CREATE_JOINABLE`, `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, `__EXTENSIONS__`.
- Endianness logic: conditional `WORDS_BIGENDIAN` definition with special handling for `AC_APPLE_UNIVERSAL_BUILD`.

Dependencies and integration role:
- Generated from `configure.ac` by `autoheader`, then turned into a concrete `config.h` by `configure`.
- Consumed by common code to gate platform-specific implementations, libc behavior, Java profiling support, and threading features.
- Tied directly to the probes and substitutions established by the Autotools macros in the build system.

Risks:
- As a template, it is not source of truth for final values; any analysis must distinguish between `#undef` placeholders and actual configured output.
- Feature-test macros like `_GNU_SOURCE` and `__EXTENSIONS__` affect system header surfaces globally; include order can matter in consumers.
- Endianness and libc flags are easy ABI hazards if generated incorrectly for cross-compiles or universal builds.

Study notes:
- This file is best read as the contract between configuration probes and portable C/C++ implementation.
- The presence of `GPROFNG_JAVA_PROFILING`, musl detection, pthread knobs, and `asm/hwprobe.h` indicates the common layer has multiple platform/runtime-specialized codepaths even though those implementations are not shown here.
