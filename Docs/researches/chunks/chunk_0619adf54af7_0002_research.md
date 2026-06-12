# Chunk Research: chunk_0619adf54af7_0002

Source path: `sources/gcc/Makefile.in`
Line range: 7604-15498

## Scope

This chunk is a generated top-level GCC `Makefile.in` region for host-side modules. It starts inside the tail of `configure-cgen` and ends immediately after `maybe-installcheck-mpfr: installcheck-mpfr`, before the body of `installcheck-mpfr`.

The visible modules are `cgen`, `dejagnu`, `etc`, `fastjar`, `fixincludes`, `flex`, `gas`, `gcc`, `gmp`, and `mpfr`. The first five simple host modules in this range mostly expose non-staged configure/build/test/install/doc/clean targets. `fixincludes`, `gas`, `gcc`, `gmp`, and `mpfr` also expose bootstrap-stage configure/build/clean targets for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`.

## APIs And Target Surface

The public interface of this chunk is the set of phony make targets it contributes to the top-level build:

- `maybe-*` wrapper targets that either stay empty or depend on the concrete target when the corresponding `@if <module>` condition is active.
- Non-staged module targets such as `configure-<module>`, `all-<module>`, `check-<module>`, `install-<module>`, `install-strip-<module>`, documentation targets (`info`, `dvi`, `pdf`, `html`, `TAGS`), install-documentation targets, `installcheck`, and clean targets (`mostlyclean`, `clean`, `distclean`, `maintainer-clean`).
- Staged bootstrap targets for selected modules: `configure-stage*-<module>`, `all-stage*-<module>`, `clean-stage*-<module>`, and aggregate hooks such as `all-stage1: all-stage1-gcc` or `clean-stage2: clean-stage2-gmp`.
- Per-module target variables such as `TARGET-cgen`, `TARGET-fixincludes`, `TARGET-gas`, `TARGET-gcc`, `TARGET-gmp`, `TARGET-mpfr`, and their staged forms (`TARGET-stage1-gcc`, etc.), which select the submake goal, normally `all`.

Recipes invoke sub-configures through `$(SHELL) $$s/$$module_srcdir/configure` with `--srcdir`, `$(HOST_CONFIGARGS)`, `--build=${build_alias}`, host/target arguments, and module-specific configure fragments. Sub-build recipes run `$(MAKE)` inside `$(HOST_SUBDIR)/<module>` with `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, stage flags, and selected tool variables.

Notable module-specific API details visible here:

- `gcc` configure and staged configure append `@gcc_host_pie@`; its build recipes also pass `$(EXTRA_GCC_FLAGS)` and export `GDCFLAGS`.
- `gmp` and `mpfr` use synthetic `--host=none-${host_vendor}-${host_os}` and `--target=none-${host_vendor}-${host_os}` configure values, pass `--disable-shared`, `LEX="touch lex.yy.c"`, and `@host_libs_picflag@`, and use `AM_CFLAGS="-DNO_ASM"` in build, check, doc, installcheck, and clean-style submakes.
- `check-gmp` and the corresponding `mpfr` pattern use `$(HOST_EXPORTS) $(EXTRA_HOST_EXPORTS)` plus `$(EXTRA_BOOTSTRAP_FLAGS)`.
- `install-gmp`, `install-strip-gmp`, `install-mpfr`, and `install-strip-mpfr` are intentionally empty in this range, unlike ordinary module install targets.

## Control Flow

The chunk is make-driven control flow rather than C/C++ execution. The common non-staged path is:

1. A `maybe-*` aggregate target becomes a dependency of the concrete target only when its module conditional is enabled.
2. `configure-<module>` ensures `$(HOST_SUBDIR)/<module>` exists, exits early if that subdirectory already has a `Makefile`, computes `topdir` from `$(srcdir)`, sets `module_srcdir`, and runs the module's `configure`.
3. `all-<module>` depends on `configure-<module>`, exports top-level host variables, enters `$(HOST_SUBDIR)/<module>`, and runs a recursive make goal such as `all`.
4. `check`, `install`, documentation, install-documentation, `installcheck`, and clean targets guard on an existing module `Makefile`, export the same environment, and delegate the requested goal to the module submake.

Bootstrap-aware modules add stage transitions. Each staged configure target first checks `$(current_stage)` and invokes the corresponding `stage*-start` target if needed. Staged build and clean targets likewise ensure the active stage is selected, then run recursive make with stage-specific `CFLAGS`, `CXXFLAGS`, `GDCFLAGS` for `gcc`, `LIBCFLAGS`, generator flags, target flags, and either `$(STAGE1_FLAGS_TO_PASS)` or `$(POSTSTAGE1_FLAGS_TO_PASS)`.

Most command failures propagate with `|| exit 1`. Existing subdirectory `Makefile` checks make configure idempotent, while missing subdirectory `Makefile` checks make doc/installcheck/clean targets no-op for unconfigured modules.

## State And Invariants

Important state carried through this chunk includes:

- `$(HOST_SUBDIR)/<module>` is the build directory for all visible modules.
- `r` and `s` are exported as the current build root and source root, respectively.
- `topdir` is recomputed per module so both absolute and relative `$(srcdir)` forms work.
- `current_stage` controls stage switching; staged recipes rely on side effects of `stage1-start`, `stage2-start`, and related targets defined outside this chunk.
- Stage variables (`STAGE1_CFLAGS`, `STAGE2_TFLAGS`, `STAGEprofile_CONFIGURE_FLAGS`, etc.) define the compiler and configure environment for each bootstrap pass.
- The `@if ... @endif` conditional blocks determine whether generated targets are active for modules such as `gas-bootstrap`, `gmp-bootstrap`, or `mpfr-bootstrap`.
- Recursive submakes inherit tool settings through explicit `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC` assignments in many documentation and clean-style recipes.

The repeated structure is an invariant of the generated top-level makefile: changing one module family without the analogous generated template change would likely make this file inconsistent with its generator.

## Dependencies

This chunk depends heavily on variables, targets, and generated substitutions defined elsewhere:

- Build variables: `SHELL`, `PWD_COMMAND`, `srcdir`, `HOST_SUBDIR`, `HOST_EXPORTS`, `EXTRA_HOST_EXPORTS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `POSTSTAGE1_HOST_EXPORTS`, and `POSTSTAGE1_FLAGS_TO_PASS`.
- Configure triplets and aliases: `build_alias`, `host_alias`, `target_alias`, `host_vendor`, and `host_os`.
- Bootstrap targets and state: `stage_current`, `stage1-start`, `stage2-start`, `stage3-start`, `stage4-start`, profile/train/feedback stage start targets, and aggregate `all-stage*` / `clean-stage*` targets.
- Helper scripts and generated substitutions: `$(srcdir)/mkinstalldirs`, module `configure` scripts, `@gcc_host_pie@`, and `@host_libs_picflag@`.
- Subdirectory makefiles and module build systems under `cgen`, `dejagnu`, `etc`, `fastjar`, `fixincludes`, `flex`, `gas`, `gcc`, `gmp`, and `mpfr`.

## Risks

The main risk is that this region is generated and highly repetitive. Manual edits can easily create subtle inconsistencies across modules or stages, especially in recursive make flags, stage-specific exports, or module-specific configure options.

Bootstrap recipes are sensitive to stage state. A missing `stage*-start`, wrong `current_stage` check, or misplaced `POSTSTAGE1_*` flag can make a stage build use the wrong compiler or libraries.

Recursive make and shell quoting are fragile here. The `for flag in $(EXTRA_HOST_FLAGS) ...; eval ...` pattern, computed `topdir`, Windows absolute-path case branch, and explicit tool-variable forwarding all assume specific quoting behavior.

`gmp` and `mpfr` are especially easy to break because their host/target aliases are intentionally rewritten to `none-${host_vendor}-${host_os}` and their install targets are empty in this region. Treating them like ordinary installable host modules would change top-level install behavior.

Because this is a `Makefile.in` template with conditional and substitution markers, analyzing it as a final concrete `Makefile` can be misleading. Some visible blocks only become meaningful after configuration/generation.

## Unresolved Cross-Chunk References

- Lines before 7604 contain the beginning of `configure-cgen`; this chunk only sees its final configure invocation and closing `@endif cgen`.
- Lines after 15498 contain the body and closing conditional for `installcheck-mpfr`, followed by the remaining `mpfr` clean targets and later modules.
- Definitions for `stage_current`, `stage*-start`, `current_stage`, stage flag variables, host exports, and aggregate top-level goals are outside this chunk.
- The generator/template responsible for this repeated makefile text is outside this range, so this chunk cannot determine whether edits should be made in `Makefile.in` directly or in the upstream template source.
- The module subdirectories' actual `configure` scripts and recursive `Makefile` targets are not visible here; this chunk only documents top-level delegation to them.
