# Chunk Research: chunk_a06eddbf5ca4_0006

Source path: `sources/gcc/Makefile.in`
Line range: 39055-46303

## Scope

This chunk is generated top-level GCC recursive make machinery. It starts inside the tail of the `install-info-c++tools` recipe, completes the remaining `c++tools` auxiliary/install/clean targets, defines full host-module target families for `gnattools`, `lto-plugin`, `libcc1`, `gotools`, `libctf`, `libsframe`, and `libgrust`, then starts the target-module section for `target-libstdc++-v3`. The range ends in the opening recipe of `install-info-target-libstdc++-v3`, so both the beginning and end are cross-chunk continuations.

## APIs and Targets

- Public make entry points are `.PHONY` targets of the form `maybe-<action>-<module>` and `<action>-<module>`. The `maybe-*` targets are empty by default and receive dependencies only inside generated `@if <module>` condition blocks.
- Remaining `c++tools` targets in this chunk cover `install-dvi`, `install-pdf`, `install-html`, `installcheck`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean`; the visible first lines also finish `install-info-c++tools`.
- `gnattools`, `libcc1`, and `gotools` use the simpler non-bootstrap host pattern: `configure-*`, `all-*`, `check-*`, `install-*`, `install-strip-*`, documentation targets (`info`, `dvi`, `pdf`, `html`, `TAGS`), documentation install targets, `installcheck`, and clean variants.
- `lto-plugin`, `libctf`, `libsframe`, and `libgrust` add bootstrapped stage APIs: `configure-stage1-*` through `configure-stage4-*`, `configure-stageprofile-*`, `configure-stagetrain-*`, `configure-stagefeedback-*`, `configure-stageautoprofile-*`, and `configure-stageautofeedback-*`, plus matching `all-stage*` and `clean-stage*` targets. These targets also attach each module to aggregate stage targets such as `all-stage2` and `clean-stage2`.
- `target-libstdc++-v3` begins the target-machine module section. It defines normal configure/all/check/install/doc targets and the same staged bootstrap configure/all/clean family, but uses target exports and target flag passing rather than host exports.
- Per-module `TARGET-<module>` variables map the recursive target name, typically `all`. Stage-specific variables such as `TARGET-stage2-libctf = $(TARGET-libctf)` and `TARGET-stage3-target-libstdc++-v3 = $(TARGET-target-libstdc++-v3)` preserve that mapping for staged recipes.

## Control Flow

- Most targets are conditionalized with generated `@if <module>` / `@endif <module>` guards. If a module is not configured into the build, its `maybe-*` targets remain no-ops and direct module targets are not generated in the active makefile.
- Configure recipes compute `r` as the build directory and `s` as `$(srcdir)`, create the module build directory with `$(SHELL) $(srcdir)/mkinstalldirs`, compute `topdir` from absolute or relative `$(srcdir)`, then run the module's `configure` script with `--srcdir`, build/host/target aliases, and module-specific config arguments.
- Non-staged host `all-*` targets depend on `configure-*`, export `$(HOST_EXPORTS)`, then recurse into `$(HOST_SUBDIR)/<module>` with `$(MAKE)` and the appropriate flag set. `gnattools`, `libcc1`, and `gotools` pass `$(STAGE1_FLAGS_TO_PASS)` even though they are not expanded into explicit stage blocks in this chunk.
- Documentation, installcheck, and clean-style recipes usually guard on an existing module `Makefile`, export host or target settings, optionally evaluate `$(EXTRA_HOST_FLAGS)` or `$(EXTRA_TARGET_FLAGS)` into shell variables, print a "Doing ..." message, then recurse into the module directory and run the corresponding submake target.
- Bootstrap configure targets first ensure the active stage by checking `$(current_stage)` and invoking `$(MAKE) <stage>-start` when needed. Stage 1 uses `$(STAGE1_CFLAGS)`/`$(STAGE1_CXXFLAGS)` and `$(STAGE1_CONFIGURE_FLAGS)`; post-stage1 variants additionally use `$(POSTSTAGE1_HOST_EXPORTS)`, `--with-build-libsubdir=$(HOST_SUBDIR)`, and their stage-specific flags.
- Bootstrap `all-stage*` targets similarly switch stages, set `TFLAGS`, recurse into the module build directory, and pass stage C/C++/library flags plus either `$(STAGE1_FLAGS_TO_PASS)` or `$(POSTSTAGE1_FLAGS_TO_PASS)`. Their `clean-stage*` partners check whether the current stage directory is active; otherwise they look for the stage-prefixed module `Makefile`, run `<stage>-start`, and then recurse with `clean`.
- `stageautoprofile` build recipes invoke `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the recursive make for bootstrapped host modules and for `target-libstdc++-v3`. `stageautofeedback` recipes pass `PERF_DATA=perf.data`.
- `target-libstdc++-v3` configure recipes add a multilib invalidation step before running configure: `$(CC_FOR_TARGET) --print-multi-lib` writes `multilib.tmp`, compares it against `multilib.out`, and removes the existing module `Makefile` if the multilib set changed.

## State and Invariants

- The generated `@if` condition names (`gnattools`, `lto-plugin-bootstrap`, `target-libstdc++-v3`, etc.) encode configuration state from the top-level configure process. Correct behavior depends on those guards matching module availability and bootstrap eligibility.
- Build-directory state is represented by module `Makefile` existence under `$(HOST_SUBDIR)/<module>` or `$(TARGET_SUBDIR)/libstdc++-v3`. Configure recipes are idempotent only while that `Makefile` remains valid.
- Stage state is carried by `$(current_stage)`, stage-start targets, stage-specific directory naming, and variables such as `STAGE2_CFLAGS`, `STAGEprofile_TFLAGS`, and `POSTSTAGE1_HOST_EXPORTS`.
- Shell state is repeatedly reconstructed inside recipes: `r`, `s`, `topdir`, `module_srcdir`, tool variables from `HOST_EXPORTS`/`RAW_CXX_TARGET_EXPORTS`, and evaluated `EXTRA_*_FLAGS`.
- `target-libstdc++-v3` persists `multilib.out`; a changed target compiler multilib layout intentionally invalidates the target library `Makefile` so configure can be rerun.
- Recipes rely on make's line-continuation shell grouping. Many commands are one logical shell script; missing backslashes, quoting changes, or reordered exports can alter behavior.

## Dependencies

- Top-level make variables and helper targets defined outside this chunk include `MAKE`, `unstage`, `stage_current`, `<stage>-start`, `PWD_COMMAND`, `srcdir`, `SHELL`, `HOST_SUBDIR`, `TARGET_SUBDIR`, `HOST_EXPORTS`, `POSTSTAGE1_HOST_EXPORTS`, `RAW_CXX_TARGET_EXPORTS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `EXTRA_TARGET_FLAGS`, `EXTRA_BOOTSTRAP_FLAGS`, `HOST_CONFIGARGS`, `TARGET_CONFIGARGS`, build/host/target aliases, and all `STAGE*` flag variables.
- Module source directories and configure scripts are assumed at `gnattools/configure`, `lto-plugin/configure`, `libcc1/configure`, `gotools/configure`, `libctf/configure`, `libsframe/configure`, `libgrust/configure`, and `libstdc++-v3/configure` relative to `$(srcdir)`.
- `lto-plugin` has extra autoconf substitutions and flag dependencies: `@extra_linker_plugin_flags@` and `@extra_linker_plugin_configure_flags@`; it is also configured with `--enable-shared`.
- `libcc1` is configured with `--enable-shared`.
- Bootstrapped host modules depend on `--with-build-libsubdir=$(HOST_SUBDIR)` after stage 1 so their configure scripts can find the staged build libraries.
- `target-libstdc++-v3` depends on `$(CC_FOR_TARGET) --print-multi-lib`, `CONFIG_SITE=no-such-file` for the non-staged configure path, and raw target C++ exports including `RAW_CXX_FOR_TARGET` for recursive builds and checks.

## Risks

- The chunk is generated and highly repetitive, so small generator/template changes can affect many targets at once. Manual edits risk inconsistent behavior between modules or stages.
- The line range starts mid-recipe for `install-info-c++tools` and ends mid-recipe for `install-info-target-libstdc++-v3`; neither boundary target can be fully validated from this chunk alone.
- Configure idempotence depends on `Makefile` existence checks. Stale `Makefile`s, stale stage directories, or changed flags not reflected in those checks can skip needed reconfiguration.
- The `eval` loop over `EXTRA_HOST_FLAGS`, `EXTRA_TARGET_FLAGS`, and `@extra_linker_plugin_flags@` converts `NAME=value` text into shell assignments. Incorrect quoting or flag contents with unexpected shell metacharacters can break recipes or export unintended variables.
- Stage switching through `$(current_stage)` and `<stage>-start` is global state. Running direct staged targets out of order or in parallel may expose races around directory selection and Makefile presence checks.
- `stageautoprofile` depends on `$(AUTO_PROFILE)` under `gcc/config/$(cpu_type)` and `stageautofeedback` assumes `perf.data`; missing or stale profile data would fail or skew profile-guided builds.
- `target-libstdc++-v3` deletes its `Makefile` when multilib output changes. That is intentional but can surprise incremental builds, especially if `$(CC_FOR_TARGET)` output varies because of environment changes rather than real target changes.
- Host and target recipes use similar target names but different export sets. Accidentally substituting `HOST_EXPORTS` for `RAW_CXX_TARGET_EXPORTS`, or `FLAGS_TO_PASS` for `TARGET_FLAGS_TO_PASS`, would misconfigure cross builds.

## Unresolved Cross-Chunk References

- The declaration and first part of `install-info-c++tools` begin before line 39055.
- The remainder of `install-info-target-libstdc++-v3` and subsequent target-library targets continue after line 46303.
- Definitions of top-level variables, aggregate targets, stage transition targets, and generated `@if` condition expansion are outside this chunk.
- The configure scripts and submodule Makefiles invoked by these recipes are outside this chunk, so their accepted flags and recursive target semantics are inferred only from the top-level invocation names.
- Other chunks must cover earlier host modules and later target modules to confirm ordering constraints among all `maybe-*`, `all-*`, `install-*`, and bootstrap aggregate targets.
