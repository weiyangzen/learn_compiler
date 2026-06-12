# Chunk Research: chunk_658d84919c64_0009

Source path: `sources/gcc/Makefile.in`
Line range: 60287-67854

## Scope

This chunk is a generated toplevel GCC `Makefile.in` region. It starts in the tail of `target-libgm2` cleanup handling, then defines target-library rule families for `libga68`, `libgomp`, `libitm`, `libatomic`, `libgrust`, and `libgcobol`. It then enters the GCC module check/cross-build rules and the bootstrap stage machinery through the beginning of `stageautoprofile-end`. The chunk ends before the full `stageautoprofile-end` body and before any later `stageautoprofile` bubble/final targets.

## APIs And Targets

The visible make API is almost entirely phony targets and conditional generated target families:

- `configure-target-libga68`, `all-target-libga68`, `check-target-libga68`, `install-target-libga68`, `install-strip-target-libga68`, documentation/install-documentation targets, `installcheck-target-libga68`, and clean variants from `mostlyclean` through `maintainer-clean`.
- `configure-target-libgomp` plus bootstrap variants `configure-stage1-target-libgomp`, `configure-stage2-target-libgomp`, `configure-stage3-target-libgomp`, `configure-stage4-target-libgomp`, `configure-stageprofile-target-libgomp`, `configure-stagetrain-target-libgomp`, `configure-stagefeedback-target-libgomp`, `configure-stageautoprofile-target-libgomp`, and `configure-stageautofeedback-target-libgomp`. Matching `all-stage*` and `clean-stage*` targets are also provided.
- `libitm` receives the standard non-bootstrap target family only.
- `libatomic` mirrors `libgomp`: normal configure/build/check/install/docs/clean targets plus configure/all/clean rules for all bootstrap and profile/autoprofile stages.
- `libgrust` and `libgcobol` receive the standard non-bootstrap target family.
- Specialized test aliases: `check-target-libgomp-c++`, `check-target-libgomp-fortran`, and `check-target-libitm-c++` run their parent target checks with `RUNTESTFLAGS` narrowed to `c++.exp` or `fortran.exp`.
- GCC language check entry points include `check-gcc-c`, `check-c`, `check-gcc-c++`, `check-c++`, `check-gcc-fortran`, `check-fortran`, `check-gcc-ada`, `check-ada`, `check-gcc-objc`, `check-objc`, `check-gcc-obj-c++`, `check-obj-c++`, `check-gcc-go`, `check-go`, `check-gcc-m2`, `check-m2`, `check-gcc-d`, `check-d`, `check-gcc-jit`, `check-jit`, `check-gcc-rust`, `check-rust`, `check-gcc-cobol`, `check-cobol`, `check-gcc-algol68`, and `check-algol68`.
- GCC utility entry points include `cross`, `gcc-site.exp`, `gcc-install-no-fixedincludes`, `unstage`, `stage`, stage start/end targets, stage bubble targets, comparison targets, bootstrap entry points, lean bootstrap entry points, `cleanstrap`, and stage-specific `distclean-*` targets.

The target families are guarded by configure-time conditionals such as `@if target-libga68`, `@if target-libgomp-bootstrap`, `@if gcc`, `@if gcc-bootstrap`, and `@if gcc-no-bootstrap`; these conditionals are resolved when the generated makefile is emitted.

## Control Flow

The target-library configure rules follow a repeated control flow. Each rule sets top-level build/source directory variables `r` and `s`, creates the target subdirectory, records `$(CC_FOR_TARGET) --print-multi-lib` output into `multilib.tmp`, compares it with `multilib.out`, removes an existing submodule `Makefile` when multilib layout changes, and skips configuration when a valid submodule `Makefile` is already present. New configurations run the submodule `configure` script from `$$s/$$module_srcdir/configure` with `--srcdir`, `$(TARGET_CONFIGARGS)`, `--build=${build_alias}`, `--host=${target_alias}`, and `--target=${target_alias}`. Normal configure targets also set `CONFIG_SITE=no-such-file` to avoid inherited site configuration.

The normal `all-target-*` rules depend on their matching `configure-target-*`, export `$(NORMAL_TARGET_EXPORTS)`, enter `$(TARGET_SUBDIR)/<lib>`, and invoke recursive `$(MAKE)` with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_TARGET_FLAGS)`, and a per-library `TARGET-target-<lib>` variable normally set to `all`.

The normal check/install targets are thin recursive wrappers. `check-target-*` runs `$(MAKE) $(TARGET_FLAGS_TO_PASS) check`; install and install-strip depend on `installdirs` and run the matching submake target. Documentation and clean-style targets first check for the submodule `Makefile`, export `EXTRA_TARGET_FLAGS` into shell variables via `sed`/`eval`, pass tool variables like `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`, then run the requested subtarget. Missing submodule makefiles are treated as no-op success for docs and clean/installcheck style targets.

Bootstrap-enabled target libraries use stage-specific configure and build paths. A `configure-stageN-target-*` first ensures the current stage is active by invoking `stageN-start` when needed, sets `TFLAGS` from the stage-specific `STAGE*_TFLAGS`, performs the same multilib check, exports target C/C++/library flags, and runs the library configure with stage-specific `$(STAGE*_CONFIGURE_FLAGS)`. Stages 2 and later also pass `--with-build-libsubdir=$(HOST_SUBDIR)`. The `all-stage*` target variants depend on their configure variant, ensure the stage is active, then recurse into the target library with `CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, their `_FOR_TARGET` equivalents, `EXTRA_TARGET_FLAGS`, `TFLAGS`, and the per-stage target variable. Autoprofile stage builds insert `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the recursive make, and autofeedback stages pass `PERF_DATA=perf.data`.

The GCC module checks run inside `gcc` with `$(HOST_EXPORTS)` and `$(GCC_FLAGS_TO_PASS)`. Composite language checks add target runtime checks where needed: C++ adds `libstdc++-v3`, `libitm-c++`, and `libgomp-c++`; Fortran adds `libquadmath`, `libgfortran`, and `libgomp-fortran`; Ada adds `libada`; Objective-C adds `libobjc`; Go adds `libgo` and `gotools`; Modula-2 adds `libgm2`; D adds `libphobos`; Cobol adds `libgcobol`; Algol68 adds `libga68`.

Bootstrap orchestration is state-machine-like. `unstage`, `stage`, and `current_stage` are dummy values outside `gcc-bootstrap`, but under bootstrap they derive from files `stage_current` and `stage_last`. Stage start targets move per-stage build directories into the active names expected by submodule makefiles. Stage end targets move active directories back into `stageN-*` names, restore prior stage directories from `prev-*`, and remove `stage_current`. Bubble targets rebuild a sequence of stages without reconfiguration. Compare targets compare object files between adjacent stages and fail the bootstrap when non-excluded differences are found. Bootstrap targets set `stage_final`, run the relevant bubble, unstage, then build `all-host all-target` with final stage `TFLAGS`.

## State And Filesystem Effects

The main persistent state in this chunk is filesystem state:

- Target library subdirectories under `$(TARGET_SUBDIR)` are created with `mkinstalldirs`.
- `multilib.tmp` and `multilib.out` record target multilib layout. A changed `multilib.out` invalidates a submodule `Makefile`.
- Submodule `Makefile` existence controls whether configure is skipped and whether doc/clean targets become no-ops.
- Bootstrap uses `stage_current`, `stage_last`, `stage_final`, `stage*-lean`, `compare`, `compare3`, and `.bad_compare` marker files.
- Bootstrap actively renames directories such as `stage1-gcc` to `gcc`, `stage2-gcc` to `prev-gcc`, and equivalent directories for host modules and `$(TARGET_SUBDIR)`.
- `distclean-stage*` targets remove stage directory globs like `stage3-*` or `stage4-*` and comparison stamps.

The target-library rules also manipulate shell environment state. They export `r`, `s`, target compiler/runtime flags, and tool variables into recursive make invocations. `EXTRA_TARGET_FLAGS` are parsed at shell runtime and re-exported for documentation and clean-style recursive targets.

## Dependencies

This chunk depends on many variables and helper macros defined outside the chunk: `PWD_COMMAND`, `srcdir`, `SHELL`, `TARGET_SUBDIR`, `HOST_SUBDIR`, `NORMAL_TARGET_EXPORTS`, `HOST_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `GCC_FLAGS_TO_PASS`, `RECURSE_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `TARGET_CONFIGARGS`, `CC_FOR_TARGET`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`, stage-specific `STAGE*_TFLAGS`, stage-specific `STAGE*_CONFIGURE_FLAGS`, `do-compare`, `do-compare3`, `extra-compare`, `AUTO_PROFILE`, and `cpu_type`.

External tools and scripts include `$(srcdir)/mkinstalldirs`, each target library's `configure` script, recursive `$(MAKE)`, `cmp`, `rm`, `mv`, `mkdir`, `sed`, `find`, shell tests, and `cat`. GCC checks depend on the `gcc` subdirectory makefile and its language-specific check targets. Runtime-library checks depend on the presence and configuration of their target libraries.

The conditional sections depend on generated configuration booleans for libraries and host modules: target libraries such as `target-libgomp` and host modules such as `bfd`, `opcodes`, `binutils`, `fixincludes`, `gas`, `gcc`, `gmp`, `mpfr`, `mpc`, `isl`, `gold`, `gettext`, `ld`, `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, `zlib`, `lto-plugin`, `libctf`, `libsframe`, and `libgrust`.

## Risks And Edge Cases

The generated recipes rely on correct shell quoting across nested make and configure invocations. `EXTRA_TARGET_FLAGS` are transformed with `sed` and evaluated by the shell; malformed flag values or unexpected quoting can corrupt the environment of documentation and clean targets.

The multilib invalidation logic removes a target library `Makefile` when `$(CC_FOR_TARGET) --print-multi-lib` changes. This is necessary for correctness, but a stale or failing target compiler can force reconfiguration churn or leave a partially configured subdirectory. The compiler command suppresses stderr, so diagnosing failures may require rerunning the command manually.

Bootstrap stage transitions use large batches of directory renames. Interrupted builds can leave active directories, `prev-*` directories, or stage marker files in inconsistent combinations. The recipes tolerate some lean-bootstrap missing-directory cases using `|| test -f stageN-lean`, but ordinary interrupted renames can still require manual cleanup.

The comparison targets only compare object files discovered under the newer stage tree and silently skip files missing from the older stage. This is consistent with GCC bootstrap behavior but means missing older objects do not directly fail comparison in this recipe.

Autoprofile stage build rules inject an `$(AUTO_PROFILE)` command from `gcc/config/$(cpu_type)` before recursive make. If the CPU-specific autoprofile hook is absent, non-executable, or produces unusable profile setup, the stage-specific target-library build can fail before invoking the submake.

The chunk is generated and highly repetitive. Manual edits in this region risk diverging one library or stage family from the corresponding generated pattern; fixes should normally be made in the generator inputs rather than only in `Makefile.in`.

## Unresolved Cross-Chunk References

The opening lines are the end of `target-libgm2` cleanup rules, so the configure/build/check/install definitions for `libgm2` are in the previous chunk.

Core make variables, exports, target lists, `@if` generation logic, comparison commands, and many stage-specific flag variables are defined earlier in `Makefile.in` or in generator sources outside this chunk.

The chunk begins after some target-library families and continues into bootstrap support; later bootstrap stages and final cleanup rules continue after line 67854. In particular, `stageautoprofile-end` is cut off in this chunk, and the corresponding `stageautoprofile-bubble`, `stageautofeedback` orchestration, any final autoprofile/autofeedback bootstrap entry points, and later tail rules must be resolved from the following chunk.

The target libraries referenced by composite checks but not defined in this chunk, such as `libstdc++-v3`, `libquadmath`, `libgfortran`, `libada`, `libobjc`, `libgo`, `gotools`, `libgm2`, and `libphobos`, are defined elsewhere in the oversized source file.
