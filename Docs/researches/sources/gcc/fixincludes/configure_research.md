# Research: sources/gcc/fixincludes/configure

## Purpose
`sources/gcc/fixincludes/configure` is the generated Autoconf configure script for the `fixincludes` subcomponent. Its job is to probe the host/build environment, decide which implementation variants and portability shims are needed, and materialize build artifacts such as `Makefile`, `mkheaders.almost`, `config.h`, `stamp-h`, and `config.status`. In practice it is the executable build-time contract derived from `configure.ac`.

## Important APIs/Data Structures
- Shell variables drive nearly all state: `local_prefix`, `TARGET`, `PICFLAG`, `LD_PICFLAG`, `MAINT`, `ac_cv_*`, `gcc_cv_*`, `CONFIG_STATUS`, `ac_config_files`, and `ac_config_headers`.
- Generated shell helper functions encapsulate Autoconf probes and error handling, especially `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_decl`, `as_fn_error`, and `as_fn_mkdir_p`.
- `confdefs.h` is the transient macro accumulator used to assemble final preprocessor definitions before `config.status` renders `config.h`.
- `config.status` is generated as a secondary shell program containing substitution logic, header instantiation logic, and file regeneration entry points.

## Control Flow
- The script starts with M4sh portability bootstrap logic: shell normalization, `PATH_SEPARATOR` detection, `IFS` setup, self-location, environment cleanup, locale forcing, and optional re-exec under a better shell.
- It parses standard configure options plus project-specific options such as `--with-local-prefix`, `--enable-twoprocess`, `--enable-host-pie`, and `--enable-maintainer-mode`.
- Target selection is resolved early. `local_prefix` defaults to `/usr/local`; `TARGET` is set to `twoprocess` or `oneprocess` based on explicit flags or host pattern matching; `SEPARATE_FIX_PROC` is emitted into `confdefs.h` when the two-process model is chosen.
- Platform-specific defines are then emitted, including `exit`/`atexit` remapping for `vax-dec-bsd*` and `EXE_EXT` from `ac_exeext`.
- Feature probing follows the standard Autoconf sequence: ANSI header checks, specific header existence checks, unlocked stdio function availability, declaration checks for libc symbols, `const` conformance, and the GCC-specific `mmap` blacklist logic.
- After the probes, it computes maintainer-mode substitutions, exports the selected `sed` program through `SED_PROGRAM`, and injects GCC version path metadata through `GCC_BASE_VER`.
- Finally it writes `config.status`, then invokes it unless `--no-create` was requested. `config.status` instantiates configured files, synthesizes `config.h` from `confdefs.h`, updates `stamp-h`, and warns about unrecognized options or datarootdir mismatches.

## Dependencies
- Generated from GNU Autoconf 2.69 output, so its structure depends directly on Autoconf/M4sh conventions.
- Consumes templates and metadata from the local tree, especially `config.h.in`-style header inputs, `Makefile.in`, and `mkheaders.in` through `config.status`.
- Relies on a working shell, `sed`, `awk`, `expr`, `grep`, `diff`, `mkdir`, compiler toolchain commands, and whatever probes `AC_PROG_CC` and related macros require.
- Encodes GCC-local macros from the Autoconf input, notably `GCC_AC_FUNC_MMAP_BLACKLIST` and `GCC_BASE_VER`.

## Integration Points
- Produces configuration outputs consumed by the `fixincludes` build and runtime scripts: `config.h` affects C compilation such as `fixfixes.c`, while `Makefile` and `mkheaders.almost` shape the build graph.
- The `TARGET`/`SEPARATE_FIX_PROC` decision integrates directly with `fixfixes.c`, where `#ifdef SEPARATE_FIX_PROC` enables the standalone `main` path for the two-process fixer model.
- `SED_PROGRAM`, `EXE_EXT`, and other defines bridge configure-time discovery into generated sources and scripts used later in the fixincludes pipeline.
- `config.status` serves as the regeneration entry point for partial rebuilds, so higher-level GCC build orchestration can rerun it without rerunning all probes.

## Risks
- Because this file is generated, manual edits are fragile and will be overwritten by regenerating from `configure.ac`.
- Probe results depend on the executing environment. Cross-compilation, unusual shells, or missing toolchain utilities can silently alter the selected feature set and produce hard-to-diagnose behavioral differences.
- The script uses compile/run tests for some checks; those are more brittle on constrained or cross environments than simple compile-only probes.
- Host pattern routing for `TARGET` and special-case blacklists can drift from reality if newer platforms need updates but only the source `configure.ac` is maintained.

## Test/Build Signals
- Strong signals of intended usage are the generated banner, Autoconf helper functions, `config.log` references, and the final creation of `Makefile`, `mkheaders.almost`, `config.h`, and `stamp-h`.
- Successful execution should leave a runnable `config.status`, populated `confdefs.h`-derived outputs, and no fatal `as_fn_error` paths.
- The presence of numerous `ac_fn_c_*` probes indicates that build health depends on successfully compiling and sometimes running temporary C test programs.
