# Chunk Research: chunk_077c9aa57375_0006

Source: `sources/newlib-cygwin/Makefile.in` lines 38667-45754

## Scope

This chunk is generated top-level Makefile logic for configuring, building, checking, installing, documenting, and cleaning target-side runtime libraries. It starts in the tail of the `configure-stage2-target-libmpx` recipe and continues through `all-target-libgo`.

Covered target modules visible in this range:

- `libmpx`
- `libvtv`
- `libcilkrts`
- `liboffloadmic`
- `libssp`
- `newlib`
- `libgcc`
- `libbacktrace`
- `libquadmath`
- `libgfortran`
- `libobjc`
- `libgo` configure/all only before the chunk ends

## Makefile API Surface

The exported API is a large set of phony make targets guarded by generated conditionals such as `@if target-libmpx`, `@if target-libvtv-bootstrap`, and `@if gcc-bootstrap`.

Main non-bootstrap target families:

- `maybe-configure-target-<module>` conditionally depends on `configure-target-<module>`.
- `configure-target-<module>` creates the target build directory, checks multilib state, and runs the module's `configure`.
- `maybe-all-target-<module>` conditionally depends on `all-target-<module>`.
- `all-target-<module>` depends on `configure-target-<module>` and invokes sub-`make` in `$(TARGET_SUBDIR)/<module>`.
- `check-target-<module>`, `install-target-<module>`, and `install-strip-target-<module>` run the corresponding sub-`make` actions.
- Documentation/tag targets: `info`, `dvi`, `pdf`, `html`, `TAGS`.
- Documentation install targets: `install-info`, `install-pdf`, `install-html`.
- Maintenance targets: `installcheck`, `mostlyclean`, `clean`, `distclean`, `maintainer-clean`.

Bootstrap target families visible here:

- `libmpx`: stage 3, stage 4, stage profile, stage feedback, stage autoprofile, and stage autofeedback configure blocks are visible; stage 1 and stage 2 are cross-chunk.
- `libvtv`: full stage 1, stage 2, stage 3, stage 4, stage profile, stage feedback, stage autoprofile, and stage autofeedback configure/build/clean families are visible.
- `libgcc`: full stage 1, stage 2, stage 3, stage 4, stage profile, stage feedback, stage autoprofile, and stage autofeedback configure/build/clean families are visible.

Every bootstrap `maybe-*` target is guarded by a corresponding `<module>-bootstrap` conditional. Normal target families are guarded by `target-<module>`. Some `configure-*` and `all-*` targets also depend on `stage_current` when `gcc-bootstrap` is active.

## Configure Control Flow

The non-bootstrap `configure-target-<module>` recipes follow a repeated control flow:

1. Some modules first run `@: $(MAKE); $(unstage)` to leave bootstrap staging context. This appears on many non-bootstrap runtime modules such as `newlib`, `libcilkrts`, `liboffloadmic`, `libssp`, `libquadmath`, `libgfortran`, `libobjc`, and `libgo`. `libvtv` and `libgcc` configure recipes in this chunk do not show that unstage prelude.
2. Set `r` to the current build directory and `s` to the absolute source directory via `$(PWD_COMMAND)`.
3. Print "Checking multilib configuration for <module>...".
4. Ensure `$(TARGET_SUBDIR)/<module>` exists with `$(SHELL) $(srcdir)/mkinstalldirs`.
5. Run `$(CC_FOR_TARGET) --print-multi-lib` into `<module>/multilib.tmp`.
6. Compare `multilib.tmp` with `multilib.out`.
7. If the multilib output changed, remove `<module>/Makefile` and replace `multilib.out`.
8. If `<module>/Makefile` already exists after the multilib check, exit successfully without reconfiguring.
9. Export the target build environment, usually through `$(NORMAL_TARGET_EXPORTS)`.
10. Compute `topdir` differently for absolute and relative `$(srcdir)` paths.
11. Set `module_srcdir=<module>`.
12. Remove `no-such-file` and run configure with `CONFIG_SITE=no-such-file $(SHELL) $$s/$$module_srcdir/configure`.
13. Pass `--srcdir`, `$(TARGET_CONFIGARGS)`, `--build=${build_alias}`, `--host=${target_alias}`, and `--target=${target_alias}`.

Notable configure deviations:

- `libvtv` uses `$(RAW_CXX_TARGET_EXPORTS)` instead of `$(NORMAL_TARGET_EXPORTS)` for both normal and staged configure recipes.
- `liboffloadmic` appends `@extra_liboffloadmic_configure_flags@` after `--target=${target_alias}`.
- Bootstrap stage configure recipes export `CFLAGS="$(CFLAGS_FOR_TARGET)"`, `CXXFLAGS="$(CXXFLAGS_FOR_TARGET)"`, and `LIBCFLAGS="$(LIBCFLAGS_FOR_TARGET)"`, and use stage-specific `$(STAGE*_CONFIGURE_FLAGS)`.
- Bootstrap stage 2 and later add `--with-build-libsubdir=$(HOST_SUBDIR)`; stage 1 leaves that slot blank in visible `libvtv` and `libgcc` recipes.
- Each bootstrap configure recipe ensures `$(current_stage)` matches the requested stage or invokes `$(MAKE) <stage>-start`.

## Build, Check, Install, and Clean Flow

The `all-target-<module>` recipes:

- Define `TARGET-target-<module>=all`.
- Depend on `configure-target-<module>`.
- Export `r`, `s`, and the target exports.
- Run `(cd $(TARGET_SUBDIR)/<module> && $(MAKE) $(BASE_FLAGS_TO_PASS) $(EXTRA_TARGET_FLAGS) $(TARGET-target-<module>))`.

Bootstrap `all-stage*-target-<module>` recipes:

- Attach themselves to aggregate stage targets such as `all-stage3`.
- Depend on the matching staged configure target.
- Run sub-`make` with `$(BASE_FLAGS_TO_PASS) $(EXTRA_TARGET_FLAGS) $(STAGE*_TFLAGS)`.
- Set `TFLAGS="$(STAGE*_TFLAGS)"` in the shell environment.

Bootstrap `clean-stage*-target-<module>` recipes:

- Attach themselves to aggregate clean targets such as `clean-stage3`.
- Remove the stage-specific build tree, for example `rm -rf $(TARGET_SUBDIR)/<module>`.

Check/install recipes:

- `check-target-<module>` runs sub-`make` with `$(TARGET_FLAGS_TO_PASS) check`.
- `install-target-<module>` and `install-strip-target-<module>` depend on `installdirs` and run sub-`make` with `install` or `install-strip`.

Documentation, tag, installcheck, and maintenance recipes:

- Depend on `configure-target-<module>`, plus generated prerequisites for install-documentation targets such as `info-target-<module>`, `pdf-target-<module>`, or `html-target-<module>`.
- Skip if `$(TARGET_SUBDIR)/<module>/Makefile` is absent.
- Export `r`, `s`, and `$(NORMAL_TARGET_EXPORTS)`.
- Iterate over `$(EXTRA_TARGET_FLAGS)` and `eval` each `NAME=value` pair into exported shell variables.
- Invoke sub-`make` with `$(BASE_FLAGS_TO_PASS)` and explicit tool overrides for `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.

## State and Side Effects

Persistent state created or consumed by this chunk:

- `$(TARGET_SUBDIR)/<module>/multilib.tmp`: transient output from `$(CC_FOR_TARGET) --print-multi-lib`.
- `$(TARGET_SUBDIR)/<module>/multilib.out`: cached multilib state used to detect when a target module must be reconfigured.
- `$(TARGET_SUBDIR)/<module>/Makefile`: presence indicates the module has already been configured; removal forces reconfigure after multilib changes.
- `$(TARGET_SUBDIR)/<module>`: per-module build directory.
- `no-such-file`: deliberately removed and assigned to `CONFIG_SITE` to prevent an ambient site file from changing configure behavior.
- Stage build directories for bootstrap-capable modules, removed by `clean-stage*-target-*`.

Important make and shell state:

- `current_stage` controls whether staged configure recipes invoke `<stage>-start`.
- Stage-specific variables include `STAGE1_TFLAGS`, `STAGE2_TFLAGS`, `STAGE3_TFLAGS`, `STAGE4_TFLAGS`, `STAGEprofile_TFLAGS`, `STAGEfeedback_TFLAGS`, `STAGEautoprofile_TFLAGS`, `STAGEautofeedback_TFLAGS`, and their matching `*_CONFIGURE_FLAGS`.
- `r` and `s` are exported into subcommands and configure invocations.
- `TFLAGS` is assigned in bootstrap recipes.
- `CFLAGS`, `CXXFLAGS`, and `LIBCFLAGS` are overridden for staged configure.

## Dependencies

Top-level dependencies visible in the recipes:

- Make conditionals generated from configure-time feature selection: `target-<module>`, `target-<module>-bootstrap`, and `gcc-bootstrap`.
- Tool variables: `$(MAKE)`, `$(SHELL)`, `$(CC_FOR_TARGET)`, `$(PWD_COMMAND)`, `cmp`, `rm`, `mv`, `sed`, and shell `case`.
- Directory helper: `$(srcdir)/mkinstalldirs`.
- Environment export macros: `$(NORMAL_TARGET_EXPORTS)` and `$(RAW_CXX_TARGET_EXPORTS)`.
- Argument-passing macros: `$(TARGET_CONFIGARGS)`, `$(BASE_FLAGS_TO_PASS)`, `$(TARGET_FLAGS_TO_PASS)`, and `$(EXTRA_TARGET_FLAGS)`.
- Build identity variables: `${build_alias}`, `${target_alias}`, `$(HOST_SUBDIR)`, `$(TARGET_SUBDIR)`, and `$(srcdir)`.
- Submodule configure scripts under `$$s/<module>/configure`.
- Aggregate targets such as `stage_current`, `stage1-start`, `stage2-start`, `all-stageN`, and `clean-stageN`, defined outside this chunk.

## Risks and Edge Cases

- The chunk is generated Makefile content. Manual edits risk being overwritten by regeneration from Makefile templates.
- The line range begins mid-recipe for `configure-stage2-target-libmpx`; interpreting that target requires the previous chunk.
- The range ends immediately after `all-target-libgo`; later `libgo` check/install/doc/clean targets are outside this chunk.
- Multilib drift intentionally deletes a module `Makefile`; interrupted builds between deletion and reconfigure could leave partial state.
- `$(CC_FOR_TARGET) --print-multi-lib` stderr is discarded. A failing or missing target compiler can produce an empty or stale `multilib.tmp` path without detailed diagnostics here.
- The documentation and clean-style recipes parse `$(EXTRA_TARGET_FLAGS)` with `eval` after a `sed` transform. Complex values containing shell metacharacters, quoting, or embedded newlines are sensitive to this generated quoting pattern.
- The `CONFIG_SITE=no-such-file` pattern suppresses site files for normal configure recipes, but staged configure recipes in this chunk do not use that assignment.
- `liboffloadmic` depends on `@extra_liboffloadmic_configure_flags@` being substituted correctly during Makefile generation. If left unsubstituted, the configure command would receive a literal Autoconf token.
- `libvtv` differs from nearby modules by using `RAW_CXX_TARGET_EXPORTS`; any cross-module refactor that assumes `NORMAL_TARGET_EXPORTS` for all targets would break this distinction.
- Some bootstrap stage variables use lowercase fragments in names, for example `STAGEprofile_TFLAGS`; this is generated intentionally but easy to mistype when comparing stages.

## Unresolved Cross-Chunk References

- The start of `configure-stage2-target-libmpx` is in the previous chunk. This chunk only shows its final configure command and closing `@endif target-libmpx-bootstrap`.
- Earlier normal `configure-target-libmpx`, `configure-stage1-target-libmpx`, and `configure-stage2-target-libmpx` declarations are outside this range.
- Later `libgo` targets after `all-target-libgo` are outside this range.
- Definitions for `NORMAL_TARGET_EXPORTS`, `RAW_CXX_TARGET_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `TARGET_CONFIGARGS`, and stage variables are outside this chunk.
- Aggregate stage targets and stage startup targets are referenced but not defined here.
- The generator templates or `Makefile.tpl`/`Makefile.def` source that produced these repeated target families are outside this chunk.
