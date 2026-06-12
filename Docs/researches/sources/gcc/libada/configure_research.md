# Research: sources/gcc/libada/configure

## Purpose
`sources/gcc/libada/configure` is the generated configure script used to prepare the Ada runtime subdirectory for a specific build/host/target combination. It materializes the policy described in `configure.ac` into executable shell logic that validates user options, probes the toolchain, computes installation directories, and emits the final `Makefile`.

## Important APIs/Data Structures
- Shell variables carrying the configuration model include canonical triplets (`build`, `host`, `target`), GCC multilib path variables (`with_multisubdir`, `with_multisrctop`, `multi_basedir`), and install path variables (`toolexecdir`, `toolexeclibdir`).
- User-facing option state is stored in `enable_version_specific_runtime_libs`, `enable_maintainer_mode`, `enable_shared`, and `with_toolexeclibdir`.
- Tool discovery and probe outputs include `CC`, `CFLAGS`, `AWK`, `LN_S`, `PICFLAG`, `default_gnatlib_target`, `have_unwind_getipinfo`, `have_getipinfo`, and `have_capability`.
- Generated-output state is coordinated through `CONFIG_FILES`, `CONFIG_COMMANDS`, and the emitted `config.status` script.

## Control Flow
- The script begins with standard Autoconf bootstrap logic, then resolves canonical build/host/target identities and GCC multilib subdirectory conventions.
- Argument parsing validates `--enable-version-specific-runtime-libs` and `--enable-maintainer-mode`, normalizes `--with-toolexeclibdir`, and folds `--enable-shared=` lists so `ada` or `libada` specifically enable the shared runtime.
- Install directory computation is a major branch. With version-specific runtimes enabled, libraries install under `$(libdir)/gcc/$(target_noncanonical)/$(version)$(MULTISUBDIR)/adalib`; otherwise the script distinguishes cross-host installs from native installs and may append `$CC -print-multi-os-directory`.
- Compiler setup runs `AC_PROG_CC`-generated logic to find a target-aware C compiler, then computes a PIC policy via host-pattern matching. Some targets force `-fpic`, some use `-fPIC`, and a few treat PIC as default or forbidden.
- Auxiliary tool checks locate `awk` and a working `ln -s`, both of which are later consumed by generated make rules.
- Runtime selection logic sets `default_gnatlib_target` to `gnatlib-shared` when shared builds are enabled, otherwise `gnatlib`.
- Unwind capability detection evaluates `with_system_libunwind` and target OS rules to decide whether `_Unwind_GetIPInfo` is available, defining `HAVE_GETIPINFO` and exporting `have_getipinfo` for makefile use.
- Header probing checks for `sys/capability.h` and exports `have_capability` so downstream compilation can add `-DHAVE_CAPABILITY`.
- The script finishes by generating `config.status`, wiring `Makefile` into `CONFIG_FILES`, and emitting the shell fragments that will instantiate configured outputs.

## Dependencies
- Depends on a POSIX shell plus Autoconf-generated helper functions embedded in the script.
- Requires GCC build-system context, including multilib-related arguments and companion files such as `Makefile.in`.
- Relies on a working C compiler able to answer target-specific queries like `-print-multi-os-directory`.
- Consumes the host system's compiler, preprocessor, linker behavior, and headers during capability detection.

## Integration Points
- `config.status` uses this script's substituted variables to generate `sources/gcc/libada/Makefile`.
- GCC's top-level and multilib orchestration pass in `with_multisubdir`, `with_multisrctop`, and target aliases that directly affect libada install layout.
- Output variables such as `PICFLAG`, `default_gnatlib_target`, `have_getipinfo`, and `have_capability` are intended for make rules and compiler command lines in the libada build.
- The script aligns libada with shared GCC conventions such as `--enable-shared`, versioned runtime installation, and cross-compiler runtime placement.

## Risks
- This is a generated file; direct edits are fragile because regeneration from `configure.ac` will overwrite them.
- Install path logic is easy to break because it mixes multilib suffixes, cross-host special cases, and version-specific runtime layout in one decision tree.
- Host-pattern PIC rules are high leverage: an incorrect branch can silently produce non-loadable shared objects or pessimized native builds.
- `_Unwind_GetIPInfo` and capability-header checks rely on target heuristics and configure-time headers, so mismatches between configure host assumptions and actual deployment environment can leak through.

## Test/Build Signals
- Successful configuration should produce `config.status` and a configured `Makefile`.
- The presence of explicit `Makefile` handling in `CONFIG_FILES` is the clearest build artifact signal in this script.
- Probe outputs such as `HAVE_GETIPINFO` and `have_capability=-DHAVE_CAPABILITY` show which compile-time feature toggles downstream code is expected to consume.
- The `default_gnatlib_target` switch between `gnatlib` and `gnatlib-shared` is a direct signal for which runtime build path configure selected.
