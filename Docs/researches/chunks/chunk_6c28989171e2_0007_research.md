# Chunk Research: chunk_6c28989171e2_0007

Source: `sources/gcc/Makefile.in`
Line range: 46304-52959

## Scope

This chunk is generated top-level make orchestration for target-side runtime libraries. It starts inside the tail of the `target-libstdc++-v3` install-info recipe, finishes the remaining `target-libstdc++-v3` auxiliary/install/clean rules, fully covers `target-libsanitizer`, `target-libvtv`, `target-libssp`, `target-newlib`, `target-libgcc`, and `target-libbacktrace`, then begins `target-libquadmath` and cuts off inside `clean-target-libquadmath`.

The chunk exposes make targets as its API surface. Most rules are guarded by autogen-style conditionals such as `@if target-libsanitizer`, `@if target-libgcc-bootstrap`, and `@if gcc-bootstrap`, so the generated dependency graph changes depending on configured components and bootstrap mode.

## APIs And Targets

### `target-libstdc++-v3` tail

Lines 46304-46531 continue from a target that began before this chunk, then define:

- `maybe-install-dvi-target-libstdc++-v3`, `install-dvi-target-libstdc++-v3`
- `maybe-install-pdf-target-libstdc++-v3`, `install-pdf-target-libstdc++-v3`
- `maybe-install-html-target-libstdc++-v3`, `install-html-target-libstdc++-v3`
- `maybe-installcheck-target-libstdc++-v3`, `installcheck-target-libstdc++-v3`
- `maybe-mostlyclean-target-libstdc++-v3`, `mostlyclean-target-libstdc++-v3`
- `maybe-clean-target-libstdc++-v3`, `clean-target-libstdc++-v3`
- `maybe-distclean-target-libstdc++-v3`, `distclean-target-libstdc++-v3`
- `maybe-maintainer-clean-target-libstdc++-v3`, `maintainer-clean-target-libstdc++-v3`

These rules delegate into `$(TARGET_SUBDIR)/libstdc++-v3` after checking for that subdirectory `Makefile`. Documentation install rules depend on their build counterparts where applicable.

### `target-libsanitizer`

Lines 46532-47801 define the complete target block for `libsanitizer`.

Public targets include `configure-target-libsanitizer`, stage-specific configure targets for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, plus non-stage `all`, `check`, `install`, `install-strip`, documentation targets, install-documentation targets, `installcheck`, and clean-family targets.

Bootstrap APIs include `all-stage*-target-libsanitizer` and `clean-stage*-target-libsanitizer`, wired into aggregate targets such as `all-stage1` and `clean-stage1`. `all-stageautoprofile-target-libsanitizer` prepends `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the recursive make, and `all-stageautofeedback-target-libsanitizer` passes `PERF_DATA=perf.data`.

This block uses `$(RAW_CXX_TARGET_EXPORTS)` and forces recursive C++ variables with `'CXX=$$(RAW_CXX_FOR_TARGET)'` and `'CXX_FOR_TARGET=$$(RAW_CXX_FOR_TARGET)'`.

### `target-libvtv`

Lines 47802-49071 mirror the `libsanitizer` shape for `libvtv`. It has normal configure, full bootstrap-stage configure/build/clean rules, `check`, install rules, documentation rules, install-documentation rules, `installcheck`, and clean-family rules.

Like `libsanitizer`, it uses `$(RAW_CXX_TARGET_EXPORTS)` and raw target C++ compiler forwarding. Stage autoprofile and autofeedback have the same `$(AUTO_PROFILE)` and `PERF_DATA=perf.data` behavior.

### `target-libssp`

Lines 49072-49556 define non-bootstrap target rules for `libssp`: configure, all, check, install, install-strip, info/dvi/pdf/html/TAGS, install-info/install-dvi/install-pdf/install-html, installcheck, and mostlyclean/clean/distclean/maintainer-clean.

Unlike `libsanitizer` and `libvtv`, no stage-specific bootstrap rules are present in this chunk for `libssp`. It uses `$(NORMAL_TARGET_EXPORTS)`.

### `target-newlib`

Lines 49557-50041 define the same non-bootstrap target pattern for `newlib`: configure, all, check, install, install-strip, documentation, install-documentation, installcheck, and clean-family rules. It also uses `$(NORMAL_TARGET_EXPORTS)`.

### `target-libgcc`

Lines 50042-51273 define the complete target block for `libgcc`, including bootstrap-stage configure/build/clean rules and the ordinary target rule family.

Special cases visible in this block:

- `check-target-libgcc` is a dummy target because the module is marked uncheckable in this generated makefile section.
- `TAGS-target-libgcc` is a dummy target because `libgcc` does not support `TAGS`.
- `install-dvi-target-libgcc` is a dummy target because `libgcc` does not support `install-dvi`.

`libgcc` uses `$(NORMAL_TARGET_EXPORTS)`, not the raw C++ export set used by `libsanitizer` and `libvtv`. Its stage build recipes still pass `CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, and corresponding `*_FOR_TARGET` variables.

### `target-libbacktrace`

Lines 51274-52543 define the complete `libbacktrace` target block with normal configure, full bootstrap-stage configure/build/clean rules, ordinary `all`, `check`, install, documentation, install-documentation, `installcheck`, and clean-family rules.

It follows the `libgcc` style: `$(NORMAL_TARGET_EXPORTS)`, stage flag propagation, `$(AUTO_PROFILE)` in the autoprofile stage, and `PERF_DATA=perf.data` in the autofeedback stage.

### `target-libquadmath` partial

Lines 52544-52959 begin the `libquadmath` block. This chunk includes configure, all, check, install, install-strip, info/dvi/pdf/html/TAGS, install-info/install-dvi/install-pdf/install-html, installcheck, mostlyclean, and the beginning of `clean-target-libquadmath`.

The `clean-target-libquadmath` recipe is cut off at the end of the chunk after setting `r`, `s`, and before the visible recursive `make clean` call is complete. `distclean-target-libquadmath`, `maintainer-clean-target-libquadmath`, and any following modules are outside this chunk.

## Control Flow

Each module uses a `maybe-*` no-op target that becomes an alias/dependency for the real target only inside the corresponding `@if target-...` block. In bootstrap builds, some configure/all targets also depend on `stage_current`.

Configure rules follow a consistent sequence:

1. Capture build and source root paths in shell variables `r` and `s`.
2. Print a multilib check message.
3. Ensure `$(TARGET_SUBDIR)/<module>` exists via `$(SHELL) $(srcdir)/mkinstalldirs`.
4. Run `$(CC_FOR_TARGET) --print-multi-lib` into `multilib.tmp`.
5. Compare `multilib.tmp` to existing `multilib.out`.
6. If the multilib set changed, remove the submodule `Makefile` and replace `multilib.out`.
7. If a submodule `Makefile` still exists, exit successfully without reconfiguring.
8. Export the target tool environment, compute `topdir` relative to `$(srcdir)`, set `module_srcdir`, and invoke the module `configure` script with `$(TARGET_CONFIGARGS)`, `--build=${build_alias}`, `--host=${target_alias}`, and `--target=${target_alias}`.

Stage configure rules add `@[ $(current_stage) = <stage> ] || $(MAKE) <stage>-start`, set `TFLAGS`, export target C/C++ flag variables, and pass stage-specific configure flags. Stages after stage1 pass `--with-build-libsubdir=$(HOST_SUBDIR)`.

Ordinary `all-*` rules depend on configure, enter the module build directory, and run recursive `$(MAKE)` with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_TARGET_FLAGS)`, and a per-module target variable such as `$(TARGET-target-libgcc)`, defaulting to `all`.

Stage `all-*` rules similarly ensure the active stage, enter the module directory, propagate target flags, pass `TFLAGS`, and invoke the stage-specific target variable. Stage clean rules choose between the live module directory and a saved `stageX-<module>` directory depending on `$(current_stage)`, then run recursive `make clean`.

Documentation and clean-family rules generally skip if the submodule `Makefile` does not exist. They evaluate `$(EXTRA_TARGET_FLAGS)` into exported shell variables, then recurse with explicit tool variables `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.

## State And Side Effects

The rules read and mutate build-tree state under `$(TARGET_SUBDIR)/<module>`:

- Create module directories with `mkinstalldirs`.
- Write `multilib.tmp` and `multilib.out`.
- Remove `<module>/Makefile` when multilib configuration changes, forcing reconfiguration.
- Create or reuse module `Makefile`s through recursive configure scripts.
- Invoke recursive build, install, test, documentation, and clean targets in module directories.
- Use stage directories such as `$(TARGET_SUBDIR)/stage1-libgcc/Makefile` as guards before stage clean rules switch stages.

Environment state is passed through make variables and shell exports. Important variables visible here include `TARGET_SUBDIR`, `srcdir`, `PWD_COMMAND`, `SHELL`, `CC_FOR_TARGET`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `TARGET_CONFIGARGS`, `build_alias`, `target_alias`, `HOST_SUBDIR`, `current_stage`, `STAGE*_TFLAGS`, `STAGE*_CONFIGURE_FLAGS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`, `NORMAL_TARGET_EXPORTS`, `RAW_CXX_TARGET_EXPORTS`, `RAW_CXX_FOR_TARGET`, `cpu_type`, and `AUTO_PROFILE`.

## Dependencies

The chunk depends on top-level make infrastructure defined elsewhere:

- Conditional generation markers: `@if ...`, `@endif ...`.
- Bootstrap stage targets: `stage_current`, `stage1-start`, `stage2-start`, `stage3-start`, `stage4-start`, `stageprofile-start`, `stagetrain-start`, `stagefeedback-start`, `stageautoprofile-start`, and `stageautofeedback-start`.
- Aggregate stage targets: `all-stage*` and `clean-stage*`.
- Directory creation script: `$(srcdir)/mkinstalldirs`.
- Per-module `configure` scripts under source subdirectories such as `libsanitizer/configure`, `libgcc/configure`, and `libbacktrace/configure`.
- Recursive module makefiles generated by configure.
- Target compiler support for `$(CC_FOR_TARGET) --print-multi-lib`.
- Tool/export macros and flag bundles defined outside this chunk.

## Risks

The configure recipes deliberately delete a module `Makefile` when `--print-multi-lib` output changes. That keeps multilib state coherent, but it means stale or unstable `CC_FOR_TARGET` output can trigger unexpected reconfiguration.

Most recipes are long single shell command chains. A quoting or variable-expansion error in `EXTRA_TARGET_FLAGS`, `RAW_CXX_FOR_TARGET`, or stage flags can affect recursive makes across many modules. The `eval` used to export `EXTRA_TARGET_FLAGS` is particularly sensitive to shell metacharacters in flag values.

Many auxiliary targets silently exit when the module `Makefile` is absent. That is useful for disabled/unconfigured modules but can hide a configuration failure if a caller expects the documentation, installcheck, or clean target to do real work.

The `@if` conditionals mean the visible make text is not the final dependency graph for every build. Any analysis of target availability must account for configure-time component selection and bootstrap mode.

Stage clean rules switch stages by invoking `<stage>-start` when `$(current_stage)` differs. If stage directories are stale or partially removed, the guard can skip cleaning or clean a different active directory than expected.

`libsanitizer` and `libvtv` force raw target C++ compiler variables, while `libssp`, `newlib`, `libgcc`, `libbacktrace`, and `libquadmath` use normal target exports. Cross-module changes to target compiler export semantics may therefore affect C++-heavy runtime libraries differently from C-oriented ones.

## Unresolved Cross-Chunk References

The chunk begins in the middle of the `install-info-target-libstdc++-v3` recipe; the target header and dependencies are before line 46304.

Earlier chunks likely contain the main `configure`, `all`, `check`, `install`, and documentation rules for `target-libstdc++-v3`; only its tail auxiliary rules are visible here.

The `target-libquadmath` block continues after line 52959. The end of `clean-target-libquadmath` and later `libquadmath` clean-family rules are not visible here.

Definitions for core variables, export macros, aggregate targets, stage transition targets, and generated conditional handling are outside this chunk.

The source templates or generator rules that produced these repeated blocks are not visible in this line range, so this chunk cannot identify whether the repetition is hand-maintained or emitted from a template.
