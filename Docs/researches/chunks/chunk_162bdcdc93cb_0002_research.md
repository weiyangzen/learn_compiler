# Chunk Research: chunk_162bdcdc93cb_0002

Source path: `sources/newlib-cygwin/Makefile.in`
Line range: 7909-15674

## Scope

This chunk is a generated top-level Makefile region that dispatches recursive build, test, install, documentation, and clean targets into host-side subdirectories. It begins inside the `etc` module target family at `maybe-install-html-etc` and continues through complete generated target families for `fastjar`, `fixincludes`, `flex`, `gas`, `gcc`, `gmp`, `mpfr`, and `mpc`. It then starts the `isl` module family and ends in the middle of `clean-stagefeedback-isl`.

The Makefile syntax includes generator conditionals such as `@if fastjar` and `@endif fastjar`; these are not shell conditionals. They are emitted by the top-level build machinery before or during Makefile generation to include module stanzas only when a module is enabled.

## APIs And Targets

The visible public surface is a set of phony make targets. Each module generally exposes:

- `maybe-configure-MODULE` and `configure-MODULE`.
- `maybe-all-MODULE`, `all-MODULE`, and `TARGET-MODULE = all`.
- `maybe-check-MODULE` and `check-MODULE`.
- `maybe-install-MODULE`, `install-MODULE`, `maybe-install-strip-MODULE`, and `install-strip-MODULE`.
- Documentation and auxiliary targets: `info-MODULE`, `dvi-MODULE`, `pdf-MODULE`, `html-MODULE`, `TAGS-MODULE`, `install-info-MODULE`, `install-pdf-MODULE`, `install-html-MODULE`, and `installcheck-MODULE`.
- Cleanup targets: `mostlyclean-MODULE`, `clean-MODULE`, `distclean-MODULE`, and `maintainer-clean-MODULE`.

The visible `etc` region only covers the tail of that module: `install-html-etc`, `installcheck-etc`, and the clean family. Its earlier configure, build, install, and documentation stanzas are outside this chunk.

`fastjar` and `flex` use the basic non-bootstrap host-module pattern. Their `check-*` targets run only when `$(host)` equals `$(target)`, documenting that they are tested only in a native toolchain. Their install and install-strip targets recurse normally into `$(HOST_SUBDIR)/MODULE`.

`fixincludes`, `gas`, `gcc`, `gmp`, `mpfr`, `mpc`, and `isl` add bootstrap-stage APIs when their corresponding `MODULE-bootstrap` condition is enabled. The visible stage targets follow the same naming pattern for stages `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`:

- `configure-stageN-MODULE`
- `maybe-all-stageN-MODULE`
- `all-stageN-MODULE`
- `maybe-clean-stageN-MODULE`
- `clean-stageN-MODULE`

These stage targets also hook into aggregate targets, for example `all-stage2: all-stage2-gcc` and `clean-stage2: clean-stage2-gcc`.

Module-specific deviations are visible:

- `gcc` passes `$(EXTRA_GCC_FLAGS)` through build, check, install, documentation, and clean recursion.
- `gmp` configures with `--host=none-${host_vendor}-${host_os}`, `--target=none-${host_vendor}-${host_os}`, `--disable-shared`, and `LEX="touch lex.yy.c"`. Its build, check, documentation, and clean recursion force `AM_CFLAGS="-DNO_ASM"`. Its top-level `install-gmp` and `install-strip-gmp` targets are intentionally empty.
- `mpfr` configures with `--disable-shared @extra_mpfr_configure_flags@`, uses `AM_CFLAGS="-DNO_ASM"` in recursive build/check/doc/clean targets, and has empty `install-mpfr` and `install-strip-mpfr`.
- `mpc` configures with `--disable-shared @extra_mpc_gmp_configure_flags@ @extra_mpc_mpfr_configure_flags@` and has empty `install-mpc` and `install-strip-mpc`.
- `isl` configures with `--disable-shared @extra_isl_gmp_configure_flags@`; its recursive build and stage-clean commands pass `V=1`.
- `fixincludes` has an empty `TAGS-fixincludes` target with a comment that fixincludes does not support TAGS.
- `stageautoprofile` build targets for bootstrap modules run `$$s/gcc/config/i386/$(AUTO_PROFILE)` before recursive `$(MAKE)`.
- `stageautofeedback` build targets pass `PERF_DATA=perf.data` to the recursive make.

## Control Flow

Each `maybe-*` target is an optional dependency wrapper. Outside a module-enabled `@if MODULE` block, `maybe-*` is an empty phony target. Inside the block, it depends on the real target, for example `maybe-all-gcc: all-gcc`.

Configuration targets compute the top-level source path and run the submodule `configure` script:

1. Export `r` as the current build directory via `${PWD_COMMAND}`.
2. Export `s` as the source directory path via `cd $(srcdir); ${PWD_COMMAND}`.
3. Skip configuration if `$(HOST_SUBDIR)/MODULE/Makefile` already exists.
4. Create the module build directory with `$(SHELL) $(srcdir)/mkinstalldirs`.
5. Export host build variables through `$(HOST_EXPORTS)`.
6. Compute `topdir` differently for absolute versus relative `$(srcdir)`.
7. Set `module_srcdir=MODULE`.
8. Invoke `$$s/$$module_srcdir/configure` with `--srcdir`, `$(HOST_CONFIGARGS)`, build/host/target aliases, and module-specific flags.

Non-bootstrap `all-MODULE` targets depend on `configure-MODULE`, enter `$(HOST_SUBDIR)/MODULE`, and invoke recursive `$(MAKE)` with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, stage flags, and module-specific additions.

Bootstrap configure targets first ensure the requested stage is active:

- They test `[ $(current_stage) = stageN ] || $(MAKE) stageN-start`.
- They use stage-specific variables such as `STAGE1_CFLAGS`, `STAGE2_CFLAGS`, `STAGEprofile_CFLAGS`, and matching `TFLAGS`.
- Stages after stage1 include `$(POSTSTAGE1_HOST_EXPORTS)` and usually add `--with-build-libsubdir=$(HOST_SUBDIR)` during configure.

Bootstrap build targets similarly force the current stage, export `r` and `s`, switch into the module directory, and invoke recursive `$(MAKE)` with stage-specific compiler flags, target compiler flags, extra host/bootstrap flags, and the stage-specific `$(TARGET-stageN-MODULE)`.

Bootstrap clean targets branch on `$(current_stage)`: if already in the matching stage, they require `$(HOST_SUBDIR)/MODULE/Makefile`; otherwise they require `$(HOST_SUBDIR)/stageN-MODULE/Makefile` and run `$(MAKE) stageN-start` before cleaning `$(HOST_SUBDIR)/MODULE`.

Documentation, install-documentation, installcheck, and clean targets use a common control pattern: skip if `./MODULE/Makefile` is missing, export `r` and `s`, export `$(HOST_EXPORTS)`, parse `$(EXTRA_HOST_FLAGS)` and module-specific flag lists into shell variables, then recurse into `$(HOST_SUBDIR)/MODULE` with tool variables such as `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.

## State And Data Effects

This chunk mutates build-tree state by creating module build directories, generating submodule Makefiles through `configure`, recursively building artifacts, installing selected host tools or documentation, running tests, and deleting generated files through clean targets.

Important state carried through recursive makes includes:

- Directory state: `r`, `s`, `topdir`, `module_srcdir`, `$(HOST_SUBDIR)`, and stage-specific directory aliases.
- Toolchain state: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.
- Build configuration state: `$(HOST_CONFIGARGS)`, `${build_alias}`, `${host_alias}`, `${target_alias}`, `${host_vendor}`, `${host_os}`, and module-specific `@extra_*@` configure substitutions.
- Bootstrap state: `$(current_stage)`, `stageN-start`, `stage_current`, `STAGEn_CFLAGS`, `STAGEn_CXXFLAGS`, `STAGEn_TFLAGS`, `STAGEn_CONFIGURE_FLAGS`, `$(POSTSTAGE1_HOST_EXPORTS)`, and `$(POSTSTAGE1_FLAGS_TO_PASS)`.
- Recursive target state: `TARGET-MODULE`, `TARGET-stageN-MODULE`, `$(TARGET-MODULE)`, and `$(TARGET-stageN-MODULE)`.

The `for flag in ...; eval ...` pattern converts make variable assignments from `EXTRA_HOST_FLAGS`, `EXTRA_GCC_FLAGS`, or `AM_CFLAGS="-DNO_ASM"` into exported shell variables for documentation and clean recursion. This means flag strings become process environment state before recursive `$(MAKE)` is invoked.

Install targets for `gmp`, `mpfr`, and `mpc` are no-ops in this range. These libraries are built as in-tree support libraries for the toolchain but are not installed by these top-level targets here.

## Dependencies

This chunk depends heavily on definitions outside the range:

- Top-level make variables: `srcdir`, `HOST_SUBDIR`, `PWD_COMMAND`, `SHELL`, `MAKE`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `HOST_EXPORTS`, `EXTRA_HOST_EXPORTS`, `EXTRA_HOST_FLAGS`, `EXTRA_BOOTSTRAP_FLAGS`, `EXTRA_GCC_FLAGS`, `STAGE1_FLAGS_TO_PASS`, `POSTSTAGE1_FLAGS_TO_PASS`, `LIBCFLAGS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, and `LIBCFLAGS_FOR_TARGET`.
- Bootstrap variables and targets: `gcc-bootstrap`, per-module `*-bootstrap` conditionals, `current_stage`, `stage_current`, `stage1-start`, `stage2-start`, `stage3-start`, `stage4-start`, `stageprofile-start`, `stagefeedback-start`, `stageautoprofile-start`, and `stageautofeedback-start`.
- Submodule source trees and configure scripts: `etc`, `fastjar`, `fixincludes`, `flex`, `gas`, `gcc`, `gmp`, `mpfr`, `mpc`, and `isl`.
- Helper scripts and generated substitutions: `$(srcdir)/mkinstalldirs`, `@extra_mpfr_configure_flags@`, `@extra_mpc_gmp_configure_flags@`, `@extra_mpc_mpfr_configure_flags@`, `@extra_isl_gmp_configure_flags@`, and `gcc/config/i386/$(AUTO_PROFILE)`.
- Submodule Makefiles must provide the recursive targets that the top-level Makefile forwards: `all`, `check`, `install`, `install-strip`, `info`, `dvi`, `pdf`, `html`, `TAGS`, install-doc targets, installcheck, and clean variants.

## Risks And Invariants

The chunk starts and ends mid-pattern. The `etc` family began before line 7909, and the `isl` bootstrap family continues after line 15674. A merged report must avoid treating either boundary as a complete module description.

The `@[ -f ./MODULE/Makefile ] || exit 0` checks use `./MODULE/Makefile`, while most recursive commands enter `$(HOST_SUBDIR)/MODULE`. This is consistent with top-level generated Makefile conventions, but it is a fragile invariant if `HOST_SUBDIR` differs from `.` or if build directories are rearranged.

The shell `eval` used to parse `EXTRA_HOST_FLAGS` and related flag variables is powerful and quoting-sensitive. Malformed or adversarial flag values could alter shell execution or incorrectly export variables. The sed expression assumes flags have an assignment-like `NAME=VALUE` shape.

Bootstrap stage control depends on `$(current_stage)` being defined and safe in shell tests. An empty or space-containing value could break expressions like `[ $(current_stage) = stage2 ]`.

Recursive make commands generally use `|| exit 1` for documentation and clean targets, while some build/check/install recursive calls rely on make's command failure propagation. Any command hidden behind shell conditionals must preserve nonzero status correctly.

Module-specific configure flags are important invariants. `gmp` uses `none-${host_vendor}-${host_os}` host/target aliases and disables assembly with `AM_CFLAGS="-DNO_ASM"` during build; changing these can affect reproducibility or bootstrap compatibility. `mpfr`, `mpc`, and `isl` use configure-time dependency flags supplied by generated substitutions, so missing substitutions can cause configure failures.

Autoprofile and autofeedback stages assume an i386-specific `$(AUTO_PROFILE)` helper path and a `perf.data` file convention. Those assumptions may not be valid for all hosts or targets unless guarded elsewhere.

Empty install targets for `gmp`, `mpfr`, and `mpc` are intentional. Treating them as missing implementation would be a maintenance mistake unless adjacent top-level policy indicates otherwise.

`fixincludes` explicitly does not support TAGS in this generated stanza. Tools expecting every module's `TAGS-*` target to recurse must account for this exception.

## Unresolved Cross-Chunk References

- The complete `etc` module target family is split with the previous chunk; only its install-html, installcheck, and clean-family targets are visible here.
- The `isl` target family is split with the next chunk; this range ends while `clean-stagefeedback-isl` is checking for `$(HOST_SUBDIR)/stagefeedback-isl/Makefile`.
- The generator that emits `@if MODULE` / `@endif MODULE` conditionals and selects enabled modules is outside this range.
- Definitions of all top-level variables, stage targets, and export macros used here are outside this chunk.
- The submodule Makefiles and configure scripts implement the actual build, check, install, documentation, and clean behavior. This chunk only dispatches to them.
- The semantics of `$(unstage)`, used in many non-bootstrap targets as `@: $(MAKE); $(unstage)`, are not visible here.
- The values substituted for `@extra_mpfr_configure_flags@`, `@extra_mpc_gmp_configure_flags@`, `@extra_mpc_mpfr_configure_flags@`, and `@extra_isl_gmp_configure_flags@` must be resolved from the configure-generation context.
