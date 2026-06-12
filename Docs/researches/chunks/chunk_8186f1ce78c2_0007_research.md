# Chunk Research: chunk_8186f1ce78c2_0007

Source path: `sources/newlib-cygwin/Makefile.in`  
Line range: 45755-53499

## Scope

This chunk is a generated top-level Makefile section for target runtime modules and the beginning of GCC bootstrap stage orchestration. It starts in the tail of the `target-libgo` rule block, covers complete or near-complete rule families for `target-libtermcap`, `target-winsup`, `target-libgloss`, `target-libffi`, `target-libjava`, `target-zlib`, `target-boehm-gc`, `target-rda`, `target-libada`, `target-libgomp`, `target-libitm`, and `target-libatomic`, then transitions into GCC language-specific check aliases and bootstrap support through the start of `stage4-start`.

## APIs and Targets

The chunk exposes many phony Make targets as its public API. Most target-library modules follow this generated naming pattern:

- `maybe-configure-target-<module>` conditionally depends on `configure-target-<module>` when the corresponding `@if target-<module>` block is enabled.
- `configure-target-<module>` creates `$(TARGET_SUBDIR)/<module>`, validates multilib state, and runs the module `configure` script.
- `maybe-all-target-<module>` and `all-target-<module>` build the module after configuration, usually via `$(MAKE) $(BASE_FLAGS_TO_PASS) $(EXTRA_TARGET_FLAGS)`.
- `maybe-check-target-<module>` and `check-target-<module>` either recurse into the module's `check` target or are dummy targets for modules marked uncheckable.
- `maybe-install-target-<module>`, `install-target-<module>`, `maybe-install-strip-target-<module>`, and `install-strip-target-<module>` perform install actions under `installdirs` unless the module is explicitly uninstallable.
- Documentation and maintenance targets include `info`, `dvi`, `pdf`, `html`, `TAGS`, `install-info`, `install-pdf`, `install-html`, `installcheck`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean` variants for each module.

Module-specific surface in this chunk:

- `target-libgo`: only the tail is visible: `check`, `install`, `install-strip`, documentation, installcheck, and cleanup targets.
- `target-libtermcap`: complete block; `check`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean` are dummy no-op targets.
- `target-winsup`: complete block; ordinary recursive `check`, install, documentation, installcheck, and cleanup targets.
- `target-libgloss`: complete block; `check-target-libgloss` is a dummy target, while install and cleanup recurse.
- `target-libffi`: complete block; `install-target-libffi` and `install-strip-target-libffi` are dummy uninstallable targets.
- `target-libjava`: complete block using `$(RAW_CXX_TARGET_EXPORTS)` and `$(EXTRA_CONFIGARGS_LIBJAVA)`, with `RAW_CXX_FOR_TARGET` overrides for `all` and `check`.
- `target-zlib`, `target-boehm-gc`, `target-rda`, and `target-libada`: complete generated blocks with standard configure/build/check/install/doc/cleanup recursion.
- `target-libgomp`: complete ordinary target block plus a larger bootstrap-specific API for staged configure, build, and clean targets.
- `target-libitm`: complete block plus a C++-specific check alias near the end.
- `target-libatomic`: complete block ending before the GCC module section.
- `check-target-libgomp-c++` and `check-target-libitm-c++`: wrappers that append `c++.exp` to `RUNTESTFLAGS` before dispatching to the normal target-library check.
- GCC language check aliases: `check-c`, `check-c++`, `check-fortran`, `check-java`, `check-ada`, `check-objc`, `check-obj-c++`, and `check-go`, each composed from a `check-gcc-*` target and relevant target-library checks.
- Bootstrap API starts here: `unstage`, `stage`, `stage1-start`, `stage1-end`, `stage1-bubble`, `distclean-stage1`, `stage2-start`, `stage2-end`, `stage2-bubble`, `bootstrap2`, `bootstrap2-lean`, `distclean-stage2`, `stage3-start`, `stage3-end`, `stage3-bubble`, `compare`, `bootstrap`, `bootstrap-lean`, `cleanstrap`, `distclean-stage3`, and the beginning of `stage4-start`.

## Control Flow

The target-module configure rules share a common shell flow:

1. Export build root `r` and source root `s` using `$(PWD_COMMAND)`.
2. Print a multilib status message.
3. Ensure `$(TARGET_SUBDIR)/<module>` exists via `$(SHELL) $(srcdir)/mkinstalldirs`.
4. Run `$(CC_FOR_TARGET) --print-multi-lib` into `multilib.tmp`.
5. Compare `multilib.tmp` against existing `multilib.out`; if changed, remove the module `Makefile` and replace `multilib.out`.
6. Skip configuration if the module `Makefile` still exists.
7. Export the module build environment, compute `topdir` from absolute or relative `$(srcdir)`, set `module_srcdir`, disable `CONFIG_SITE` with `no-such-file` for ordinary modules, and invoke `$$s/$$module_srcdir/configure` with `--srcdir`, `$(TARGET_CONFIGARGS)`, `--build=${build_alias}`, `--host=${target_alias}`, and `--target=${target_alias}`.

The normal `all-target-*` flow depends on `configure-target-*`, exports root/source variables, applies either `$(NORMAL_TARGET_EXPORTS)` or module-specific exports, changes into `$(TARGET_SUBDIR)/<module>`, and invokes recursive make. Documentation and cleanup flows first check for the module `Makefile`; missing module Makefiles are treated as a successful no-op.

`libgomp` has additional bootstrap control flow. `configure-stage{1,2,3,4,profile,feedback,autoprofile,autofeedback}-target-libgomp` ensures the requested stage is active by invoking `<stage>-start` when `$(current_stage)` does not match. These staged configure targets rerun the same multilib invalidation check, then configure with stage-specific `TFLAGS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`, and `STAGE*_CONFIGURE_FLAGS`; all stages after stage 1 add `--with-build-libsubdir=$(HOST_SUBDIR)`.

`all-stage*-target-libgomp` targets depend on the corresponding staged configure target, enter `$(TARGET_SUBDIR)/libgomp`, pass target flags and stage `TFLAGS`, and invoke `$(TARGET-stage*-target-libgomp)`. Their paired `clean-stage*-target-libgomp` targets detect whether the currently active stage already exposes `$(TARGET_SUBDIR)/libgomp/Makefile`; otherwise they require a saved `$(TARGET_SUBDIR)/stage*-libgomp/Makefile` and call `<stage>-start` before cleaning.

GCC language check targets first recurse into `gcc` with `$(GCC_FLAGS_TO_PASS)` and then alias aggregate language checks to target runtime checks. For example, `check-c++` depends on `check-gcc-c++`, `check-target-libstdc++-v3`, `check-target-libitm-c++`, and `check-target-libgomp-c++`.

The bootstrap flow uses `stage_current` and `stage_last` files. `<stage>-start` targets call `$(stage)` to end any active stage, write the active stage markers, create stage directories, move saved `stageN-<component>` directories into live names, and for stages after 1 move the previous stage to `prev-<component>`. `<stage>-end` targets reverse that mapping and remove `stage_current`. Bubble targets rebuild cumulative stages without reconfiguration, optionally pruning older stage directories under lean bootstrap. `compare` ends the active stage, compares stage 2 and stage 3 object files using `$(do-compare)`, records failures in `.bad_compare`, and stamps `compare` on success.

## State and Artifacts

Persistent state managed in this chunk includes:

- Per-module build directories under `$(TARGET_SUBDIR)/<module>`.
- Per-module multilib sentinel files `multilib.tmp` and `multilib.out`; changes invalidate the module `Makefile`.
- Per-module generated `Makefile` presence, used as the main "configured" state check.
- `stage_current`, `stage_last`, and `stage_final`, which coordinate bootstrap stage selection and final requested stage.
- Stage directories such as `stage1-gcc`, `stage2-gcc`, `stage3-gcc`, `stageN-$(TARGET_SUBDIR)`, and temporary `prev-*` directories used while switching stages.
- Lean-bootstrap marker files like `stage1-lean` and `stage2-lean`.
- `compare` stamp and `.bad_compare` result file for bootstrap object comparison.
- `PERF_DATA=perf.data` passed only for `all-stageautofeedback-target-libgomp`.

The chunk does not define the values of most variables it relies on; it consumes variables generated earlier in `Makefile.in` or supplied by configure and the caller.

## Dependencies

Key Make and shell dependencies visible in this chunk:

- Recursive make: `$(MAKE)`, `$(BASE_FLAGS_TO_PASS)`, `$(TARGET_FLAGS_TO_PASS)`, `$(GCC_FLAGS_TO_PASS)`, `$(RECURSE_FLAGS_TO_PASS)`, `$(EXTRA_TARGET_FLAGS)`.
- Export blocks: `$(NORMAL_TARGET_EXPORTS)`, `$(RAW_CXX_TARGET_EXPORTS)`, `$(HOST_EXPORTS)`.
- Directory and path helpers: `$(PWD_COMMAND)`, `$(SHELL)`, `$(srcdir)/mkinstalldirs`, `$(HOST_SUBDIR)`, `$(TARGET_SUBDIR)`.
- Toolchain variables: `$(CC_FOR_TARGET)`, `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`, `RAW_CXX_FOR_TARGET`.
- Configure variables: `$(TARGET_CONFIGARGS)`, `${build_alias}`, `${target_alias}`, `$(EXTRA_CONFIGARGS_LIBJAVA)`, `$(STAGE*_CONFIGURE_FLAGS)`.
- Stage variables: `$(current_stage)`, `$(STAGE*_TFLAGS)`, `$(CFLAGS_FOR_TARGET)`, `$(CXXFLAGS_FOR_TARGET)`, `$(LIBCFLAGS_FOR_TARGET)`, `$(LEAN)`, `$(STAMP)`, `$(objext)`, `$(do-compare)`.
- External POSIX-ish commands: `cd`, `test`, `cmp`, `rm`, `mv`, `mkdir`, `find`, `sed`, `cat`, `echo`, and shell conditionals.
- Conditional Makefile generation markers: `@if target-*`, `@if gcc-bootstrap`, `@if target-libgomp-bootstrap`, `@if gcc`, `@if gcc-no-bootstrap`, and module conditionals such as `@if bfd`, `@if gas`, `@if zlib`.

## Risks and Edge Cases

- The generated shell recipes rely on many unquoted Make variables. Paths with whitespace or unusual shell metacharacters in `$(TARGET_SUBDIR)`, `$(HOST_SUBDIR)`, or module paths could break, though this is typical for this vintage top-level Makefile style.
- Multilib invalidation removes a module `Makefile` whenever `--print-multi-lib` output changes. This is correct for stale configuration, but a failed subsequent configure leaves the module unconfigured until rerun.
- Documentation and cleanup targets silently succeed when the module `Makefile` is absent. That prevents failures for unconfigured modules but can hide cases where a module was expected to be configured.
- Dummy targets for `libtermcap`, `libgloss`, and uninstallable `libffi` intentionally mask unsupported operations; aggregate targets must know that "success" may mean "not supported".
- `libjava` uses raw C++ exports and overrides `CXX`/`CXX_FOR_TARGET`; it is sensitive to `RAW_CXX_FOR_TARGET` being defined consistently with the broader toolchain bootstrap state.
- Stage switching is implemented by moving directories. An interrupted run can leave live names, `stageN-*`, or `prev-*` directories inconsistent with `stage_current` and `stage_last`.
- Lean bootstrap deletes older `stageN-*` directories and stamps `stageN-lean`; this makes later `compare` impossible for deleted stages and changes the recovery path.
- `compare` uses `find stage3-* -name "*$(objext)"` and path rewriting to compare with stage 2. It depends on stable stage directory naming and may skip files absent from stage 2.
- Several staged `libgomp` configure targets share the same `$(TARGET_SUBDIR)/libgomp` live directory and `multilib.out`. Incorrect stage activation can configure or clean the wrong stage.
- `all-stageautoprofile-target-libgomp` invokes `$$s/gcc/config/i386/$(AUTO_PROFILE)` before make, creating an architecture-specific dependency visible only in this stage path.

## Unresolved Cross-Chunk References

- The beginning of the `target-libgo` block is before this chunk; configure/all behavior and any special `libgo` settings must be resolved from the previous chunk.
- Earlier chunks define global variables used throughout this chunk, including export blocks, flag bundles, `TARGET_SUBDIR`, `HOST_SUBDIR`, `do-compare`, `AUTO_PROFILE`, and conditionals expanded from configure.
- Target-library blocks referenced by aggregate GCC checks but not fully visible here include `libstdc++-v3`, `libquadmath`, `libgfortran`, and `libobjc`.
- The bootstrap support starts in this chunk but continues beyond the line range. `stage4-start` is cut off mid-component list, and `stage4-end`, later profile/feedback stages, final bootstrap targets, and cleanup rules must be read from the next chunk.
- The source `Makefile.tpl` or generator logic is not visible here, so the reason for module-specific dummy targets and export differences must be inferred from generated output unless correlated with earlier template chunks.
