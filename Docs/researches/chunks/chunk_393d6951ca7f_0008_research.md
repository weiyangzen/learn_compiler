# Chunk Research: chunk_393d6951ca7f_0008

Source path: `sources/gcc/Makefile.in`  
Line range: 52960-60286

## Scope

This chunk is generated top-level Makefile plumbing for target-side GCC runtime and support libraries. It begins in the tail of the `target-libquadmath` maintenance-clean section and then defines full `configure`, `all`, `check`, install, documentation, installcheck, and clean-family rules for these target modules:

- `libgfortran` at lines 53028-53510.
- `libobjc` at lines 53513-53962.
- `libgo` at lines 53965-54446.
- `libphobos` at lines 54450-55716, including bootstrap stage rules.
- `libtermcap` at lines 55720-56138, with dummy clean-family targets.
- `winsup` at lines 56140-56621.
- `libgloss` at lines 56625-57099.
- `libffi` at lines 57105-57574, with dummy install targets.
- `zlib` at lines 57580-58846, including bootstrap stage rules.
- `rda` at lines 58850-59331.
- `libada` at lines 59335-59816.
- `libgm2` begins at lines 59820-60286 and continues past this chunk.

## APIs And Targets

The public API of this chunk is a large set of phony Make targets, all following GCC top-level naming conventions:

- `maybe-<operation>-target-<module>` wrapper targets. These are empty unless the corresponding `@if target-...` automake/autogen conditional is enabled, in which case they depend on the concrete operation target.
- Concrete operation targets such as `configure-target-libgfortran`, `all-target-libgo`, `check-target-libada`, `install-target-winsup`, `info-target-zlib`, `distclean-target-rda`, and so on.
- Bootstrap-aware stage targets for `libphobos` and `zlib`: `configure-stage{1,2,3,4,profile,train,feedback,autoprofile,autofeedback}-target-...`, `all-stage...-target-...`, and `clean-stage...-target-...`.
- Aggregate hooks for bootstrap stage builds such as `all-stage1: all-stage1-target-libphobos`, `clean-stagefeedback: clean-stagefeedback-target-zlib`, etc.

Most concrete non-bootstrap targets expose a uniform recursive-make adapter:

1. Establish `r` as the build directory and `s` as the source directory through `$(PWD_COMMAND)`.
2. Apply `$(NORMAL_TARGET_EXPORTS)` for target-tool environment.
3. Enter `$(TARGET_SUBDIR)/<module>`.
4. Invoke `$(MAKE)` with either `$(BASE_FLAGS_TO_PASS)` plus `$(EXTRA_TARGET_FLAGS)` or `$(TARGET_FLAGS_TO_PASS)`, depending on the operation.

The configured subdirectory is the target build tree, not the source tree. `module_srcdir` maps to the source component name, for example `libgfortran`, `libobjc`, `libphobos`, or `zlib`.

## Configure Flow

Each normal `configure-target-<module>` block performs the same control flow:

- If `gcc-bootstrap` is enabled, the configure target depends on `stage_current`.
- It checks multilib layout by creating `$(TARGET_SUBDIR)/<module>/multilib.tmp` from `$(CC_FOR_TARGET) --print-multi-lib`.
- If `multilib.out` exists and differs from the temporary output, it removes the module `Makefile` and replaces `multilib.out`. This forces reconfiguration on multilib layout changes.
- If a module `Makefile` already exists after the multilib check, the rule exits successfully and skips configure.
- It creates the target subdirectory using `$(SHELL) $(srcdir)/mkinstalldirs`.
- It computes `topdir` from `$(srcdir)`, handling absolute Unix paths and drive-qualified Windows paths separately from relative source paths.
- It invokes the module's `configure` script with `--srcdir`, `$(TARGET_CONFIGARGS)`, `--build=${build_alias}`, `--host=${target_alias}`, and `--target=${target_alias}`.

Normal configure blocks for most modules include `@: $(MAKE); $(unstage)` before shell work, but `libphobos` and `zlib` normal configure blocks in this chunk omit that line. The omission is visible locally and may reflect generator differences for bootstrap-enabled target modules.

## Build, Check, Install, And Documentation Flow

The `all-target-<module>` rules depend on their matching configure targets and recursively run the module's default target through a module-specific variable such as `TARGET-target-libgfortran=all`. Check rules use `$(TARGET_FLAGS_TO_PASS)` and invoke `check` in the module subdirectory.

Install rules usually depend on `installdirs` and invoke `install` or `install-strip` using `$(TARGET_FLAGS_TO_PASS)`. `libffi` is an exception: `install-target-libffi` and `install-strip-target-libffi` are dummy targets because the chunk labels it "uninstallable".

Documentation and maintenance operations use a more explicit flag-export loop:

- For `info`, `dvi`, `pdf`, `html`, `TAGS`, `install-info`, `install-dvi`, `install-pdf`, `install-html`, `installcheck`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean`, the rule first checks that `$(TARGET_SUBDIR)/<module>/Makefile` exists and returns success if not.
- It exports `r`, `s`, and `$(NORMAL_TARGET_EXPORTS)`.
- It iterates over `$(EXTRA_TARGET_FLAGS)`, using `sed` plus `eval` to convert `NAME=value` strings into exported shell variables.
- It recursively invokes `$(MAKE) $(BASE_FLAGS_TO_PASS)` with explicit tool variable forwarding for `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`, then requests the operation.

`libtermcap` is another exception: `mostlyclean`, `clean`, `distclean`, and `maintainer-clean` are explicitly empty because the library does not support those operations.

## Bootstrap Stage Flow

`libphobos` and `zlib` have expanded bootstrap-stage support guarded by `target-libphobos-bootstrap` and `target-zlib-bootstrap`. Each stage configure target:

- Ensures the requested stage is active, otherwise calls `<stage>-start`.
- Creates the module target subdirectory.
- Runs the same multilib invalidation logic as normal configure.
- Exports stage-specific `TFLAGS`, target `CFLAGS`, `CXXFLAGS`, and `LIBCFLAGS`.
- Runs the module configure script with stage-specific configure flags.

Stage 1 configure uses `$(STAGE1_CONFIGURE_FLAGS)` and does not pass `--with-build-libsubdir`. Stages 2, 3, 4, profile, train, feedback, autoprofile, and autofeedback pass `--with-build-libsubdir=$(HOST_SUBDIR)` plus their corresponding `$(STAGE*_CONFIGURE_FLAGS)` variable.

Each stage `all` target depends on its stage configure target, starts the matching bootstrap stage if needed, enters the normal module directory, and invokes recursive `make` with target compile flags and `TFLAGS`. The `stageautoprofile` rules run `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before `make`; the `stageautofeedback` rules pass `PERF_DATA=perf.data`.

Each stage `clean` target checks either the live module `Makefile` or the staged directory `$(TARGET_SUBDIR)/<stage>-<module>/Makefile`, starts the relevant stage if cleaning an inactive stage, then runs `make clean` in `$(TARGET_SUBDIR)/<module>`.

## State And Side Effects

The primary persistent state is in target build directories under `$(TARGET_SUBDIR)`:

- `<module>/Makefile` indicates that a target module has been configured and lets later configure rules exit early.
- `<module>/multilib.out` records the last `$(CC_FOR_TARGET) --print-multi-lib` result.
- `<module>/multilib.tmp` is transient and is removed or moved into `multilib.out`.
- Stage clean rules also probe staged directories such as `stage1-libphobos`, `stagefeedback-zlib`, and similar names before switching stages.

The rules modify build-tree state by creating directories, deleting stale `Makefile`s after multilib changes, invoking configure scripts, recursively building/installing/checking submodules, and cleaning submodule outputs. They also depend heavily on shell environment state from `NORMAL_TARGET_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, and `EXTRA_TARGET_FLAGS`.

## Dependencies

Visible Makefile-level dependencies include:

- Bootstrap orchestration: `gcc-bootstrap`, `stage_current`, `<stage>-start`, `all-stage<...>`, and `clean-stage<...>`.
- Directory helpers and shell commands: `$(SHELL)`, `$(srcdir)/mkinstalldirs`, `$(PWD_COMMAND)`, `sed`, `cmp`, `rm`, `mv`, `test`, and shell `case`.
- Toolchain variables: `CC_FOR_TARGET`, target `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.
- Configure variables: `TARGET_CONFIGARGS`, `build_alias`, `target_alias`, `HOST_SUBDIR`, and stage-specific configure flag variables.
- Recursive make payload variables: `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`, and stage `TFLAGS`.
- Source module configure scripts under `$$s/<module>/configure`.

## Risks And Edge Cases

- The repeated `eval` conversion of `$(EXTRA_TARGET_FLAGS)` relies on sed parsing of `NAME=value`; embedded quotes, shell metacharacters, or unusual variable names can alter shell behavior.
- Multilib reconfiguration is coarse: any change in `--print-multi-lib` removes only the module `Makefile`, relying on the submodule configure/build system to recover remaining generated state.
- Configure rules suppress stderr from `$(CC_FOR_TARGET) --print-multi-lib`; failures can leave empty or misleading multilib data unless the rest of the rule fails later.
- Several recursive rules assume the module subdirectory exists and contains a valid `Makefile`; many docs and clean-family rules exit silently if it is missing.
- Bootstrap stage rules use the normal module directory after switching stages. Correctness depends on external stage machinery renaming or staging directories consistently.
- `stageautoprofile` depends on `$(cpu_type)` and `$(AUTO_PROFILE)` resolving to an executable script path under `gcc/config`; failures there precede the recursive `make`.
- The chunk starts and ends mid-module: earlier `libquadmath` rules and later `libgm2` maintenance-clean completion are outside this range.

## Unresolved Cross-Chunk References

- Definitions of `NORMAL_TARGET_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `TARGET_SUBDIR`, `CC_FOR_TARGET`, `unstage`, and stage control targets are outside this chunk.
- The generator conditionals `@if target-...`, `@if gcc-bootstrap`, and `@if target-...-bootstrap` are emitted by the Makefile generation system; their source templates are not visible here.
- The preceding chunk contains the beginning of `target-libquadmath`, including configure/all/check/install/docs and at least part of clean handling before this chunk's `distclean` and `maintainer-clean` tail.
- The following chunk contains the remainder of `target-libgm2` after `maintainer-clean-target-libgm2` and likely continues with later target modules or aggregate dependencies.
- The exact semantics of `stage_current`, `<stage>-start`, staged directory naming, and `$(unstage)` must be resolved from earlier Makefile sections.
