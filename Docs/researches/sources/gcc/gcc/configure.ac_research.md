# Research: sources/gcc/gcc/configure.ac

## Purpose

`configure.ac` is GCC's host-side autoconf specification for the `gcc/` subtree. It defines how `configure` validates the environment, parses user-supplied build options, discovers toolchain components, probes host and target capabilities, and emits configuration headers, substituted make variables, and generated helper scripts. The file is the control center for translating a source checkout plus build flags into a concrete compiler build configuration.

## Important APIs/data structures

- Autoconf entry and output macros:
  - `AC_INIT`, `AC_CONFIG_SRCDIR(tree.cc)`, `AC_CONFIG_MACRO_DIRS([../config] [..])`, `AC_CONFIG_HEADER(auto-host.h:config.in)`.
  - `AC_CONFIG_FILES($all_outputs)` and `AC_OUTPUT` finalize generated files.
- Canonicalization and GCC-specific configuration macros:
  - `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`.
  - `ACX_NONCANONICAL_HOST`, `ACX_NONCANONICAL_TARGET`, `GCC_TOPLEV_SUBDIRS`, `GCC_BASE_VER`, `GCC_PICFLAG_FOR_TARGET`, `GCC_AC_ENABLE_DECIMAL_FLOAT`, `GCC_STDINT_TYPES`.
- Option parsing and exported configuration state:
  - `AC_ARG_WITH(...)` and `AC_ARG_ENABLE(...)` populate shell variables such as `TARGET_SYSTEM_ROOT`, `gcc_gxx_include_dir`, `enable_multilib`, `enable_gcov`, `gcc_enable_stdlib_opt`, `DEFAULT_LINKER`, and `DEFAULT_ASSEMBLER`.
  - `AC_SUBST(...)` exports many derived values into makefile templates, such as `SYSROOT_CFLAGS_FOR_TARGET`, `CFLAGS`, `CXXFLAGS`, `PICFLAG_FOR_TARGET`, `COLLECT2_LIBS`, `ZSTD_*`, `ORIGINAL_AS_FOR_TARGET`, `ORIGINAL_LD_FOR_TARGET`, `objdir`, and many feature toggles.
  - `AC_DEFINE` and `AC_DEFINE_UNQUOTED` populate `auto-host.h` with preprocessor-level feature and policy decisions, including `ENABLE_ANALYZER`, `ENABLE_OFFLOADING`, `HAVE_GNU_LD`, `HAVE_ZSTD_H`, `DEFAULT_LINKER`, and many assembler/linker capability macros.
- Generated helper artifacts:
  - `AC_CONFIG_COMMANDS([gccdepdir], ...)` creates dependency directories under build subtrees.
  - `AC_CONFIG_FILES(as:exec-tool.in, ...)`, `AC_CONFIG_FILES(collect-ld:exec-tool.in, ...)`, `AC_CONFIG_FILES(nm:exec-tool.in, ...)`, and `AC_CONFIG_FILES(dsymutil:exec-tool.in, ...)` create wrapper executables around selected external tools.
- Probe caches and shell variables act as the script's de facto data structures:
  - Cached probe variables such as `gcc_cv_collect2_libs`, `gcc_cv_header_zstd_h`, `gcc_cv_as`, and `gcc_cv_ld`.
  - Derived booleans like `solaris_as_bool`, `gnu_ld_bool`, `gcc_enable_stdlib_opt`, `DARWIN_DO_EXTRA_RPATH`.

## Control flow

1. Initialization and sanity checks run first. The script establishes source roots and canonical build/host/target triples, reads `BASE-VER`, and rejects unsafe environment settings like `LIBRARY_PATH` or `GCC_EXEC_PREFIX` containing the current directory.
2. Directory and sysroot options are normalized next. Flags such as `--with-local-prefix`, `--with-native-system-header-dir`, `--with-build-sysroot`, `--with-sysroot`, `--with-gxx-include-dir`, and `--with-gxx-libcxx-include-dir` compute installation-time include and sysroot paths, including relocatable sysroot handling.
3. Default tool overrides are parsed early. `--with-ld`, `--with-as`, `--with-windres`, and `--with-dsymutil` are validated for executability and turned into `DEFAULT_*` preprocessor definitions when present.
4. Compiler discovery and language selection follow. `AC_PROG_CC`, `AC_PROG_CXX`, `ACX_PROG_GNAT`, and `ACX_PROG_GDC` locate host compilers; the script then switches to `AC_LANG(C++)` and sanitizes optimization flags for non-bootstrap builds.
5. The middle of the file performs broad host capability discovery. This includes header, type, function, library, and feature tests; warning policy setup; checking-mode configuration; optional package detection like zstd; and user-facing toggles such as analyzer, gcov, threads, TLS, offloading, fixed-point, multilib, and multiarch.
6. The later sections identify the assembler and linker that the eventual driver will invoke, determine whether they are GNU, Solaris, Darwin, gold, or other variants, and then run many target/tool-specific capability probes that define fine-grained feature macros.
7. Final output generation collects `all_outputs`, emits wrapper scripts and other configured files through `AC_CONFIG_FILES`, runs `AC_CONFIG_COMMANDS` hooks, and completes with `AC_OUTPUT`.

## Dependencies

- Source-tree anchors and generated headers:
  - Anchors on `tree.cc` for source directory validation.
  - Writes `auto-host.h` from `config.in`.
  - Reads `BASE-VER` to derive GCC versioning.
- Autoconf/automake/libtool ecosystem:
  - Uses standard autoconf macros and GCC-local macro libraries from `../config` and `..`.
  - Uses `AC_PROG_LIBTOOL` and `AM_*` macros for libtool and localization/header checks.
- External toolchain programs:
  - Host compilers: `cc`, `c++`, GNAT, GDC.
  - Binutils and related tools: assembler, linker, `windres`, `dsymutil`, `nm`, `ranlib`, `makeinfo`, `flex`, `bison`, `python3`, `sphinx-build`.
- Host libraries and headers:
  - Probes optional libraries such as `exc`, `kstat`, `m`, `dl`, `rt`, `zstd`.
  - Probes many libc and system headers and compiler-visible types.
- Template inputs for generated wrappers:
  - `exec-tool.in` is used for `as`, `collect-ld`, `nm`, and `dsymutil` wrapper generation.

## Integration points

- Provides `auto-host.h`, which downstream GCC sources include to gate compiled features and platform behavior.
- Supplies substituted variables to makefile templates via `AC_SUBST`, influencing how the build system invokes tools, chooses include roots, links optional libraries, and enables subsystems.
- Generates wrapper executables that let the just-built compiler driver use the intended assembler, linker, and related tools during staged builds.
- Coordinates language front-end availability and optional subsystems such as Ada, D, analyzer, offloading, gcov, and documentation builders.
- Encodes assumptions that other parts of GCC depend on, such as whether GNU ld/as are in use, whether zstd is available for LTO compression, and which assembler directives or linker behaviors can be emitted safely.

## Risks

- The file is large and stateful, so later sections depend heavily on earlier shell-variable normalization. Small edits can change behavior far from the modified block.
- Misdetected or user-overridden tool paths can produce a valid `configure` run but an unusable staged compiler if wrapper generation and feature probing diverge.
- Cross-compilation paths are particularly fragile because some assembler/linker probes intentionally fall back to build-to-target tools and assume they match host-to-target behavior.
- Many features are enabled by side effects on `AC_DEFINE` and `AC_SUBST`; missing one export can silently skew generated headers or make variables.
- The script hard-fails on some environment mistakes and optional dependency requests, such as explicit zstd configuration without a usable `zstd.h`, which is correct but can be disruptive during automation.

## Test/build signals

- Positive signals:
  - Successful `configure` generation of `auto-host.h`, dependency directories, and configured files from `AC_CONFIG_FILES($all_outputs)`.
  - Correct creation of wrapper tools like `as`, `collect-ld`, `nm`, and `dsymutil` when external tools are not simple in-tree defaults.
  - Expected `config.log` evidence for detected libraries, headers, and target tool capabilities.
- Negative signals:
  - Immediate `AC_MSG_ERROR` failures for invalid environment variables or invalid `--with-*` arguments.
  - Missing optional tools such as `flex`, `bison`, `python3`, or documentation tools can degrade feature availability or generated artifacts.
  - Incorrect feature probes show up later as compile failures in GCC sources gated by `auto-host.h`, or as link/runtime failures in staged driver-tool interactions.
