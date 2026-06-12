# Research: sources/gcc/Makefile.in

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_aad4c4be090b_0001: lines 1-7603
- chunk_0619adf54af7_0002: lines 7604-15498
- chunk_27b1c6f70568_0003: lines 15499-23389
- chunk_6dbfb374a23d_0004: lines 23390-30417
- chunk_8d1041ee0b19_0005: lines 30418-39054
- chunk_a06eddbf5ca4_0006: lines 39055-46303
- chunk_6c28989171e2_0007: lines 46304-52959
- chunk_393d6951ca7f_0008: lines 52960-60286
- chunk_658d84919c64_0009: lines 60287-67854
- chunk_31db3a873856_0010: lines 67855-70192

## Synthesized Findings

### chunk_aad4c4be090b_0001 lines 1-7603

# Chunk Research: chunk_aad4c4be090b_0001

Source: `sources/gcc/Makefile.in`
Line range: 1-7603

## Scope

This chunk is the opening of GCC's generated top-level `Makefile.in`. It establishes the global autoconf-substituted build state, environment export macros, stage/bootstrap flag machinery, recursive target groups, install/clean/check wrappers, and the beginning of generated per-module rules. The per-module section fully covers build-machine modules and the host modules `bfd`, `opcodes`, `binutils`, and `bison`; it starts `configure-cgen` but stops before that rule's configure invocation is complete.

## APIs and Targets

The public API of this chunk is the top-level make target surface:

- Aggregates: `all`, `configure-host`, `configure-target`, `all-build`, `all-host`, `all-target`, `check`, `install`, `install-strip`, `install.all`, `install-no-fixedincludes`, `info`, `dvi`, `pdf`, `html`, `TAGS`, `clean`, `mostlyclean`, `distclean`, `maintainer-clean`, `realclean`, `installdirs`, `dir.info`, `vimrc`, and `clang-format`.
- Dispatcher targets: `do-info`, `do-dvi`, `do-pdf`, `do-html`, `do-TAGS`, `do-install-info`, `do-install-dvi`, `do-install-pdf`, `do-install-html`, `do-installcheck`, `do-mostlyclean`, `do-clean`, `do-distclean`, `do-maintainer-clean`, and `do-check`.
- Build-machine module targets for `libiberty`, `bison`, `flex`, `m4`, `texinfo`, `fixincludes`, and `libcpp`: `configure-build-*`, `maybe-configure-build-*`, `all-build-*`, and `maybe-all-build-*`.
- Host module targets for `bfd`, `opcodes`, and `binutils`: non-stage `configure-*`, `all-*`, `check-*`, `install-*`, `install-strip-*`, documentation/tag/install-doc targets, clean targets, plus bootstrap stage variants for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`.
- Host module targets for `bison`: non-stage configure/all/check/install/install-strip, documentation/tag/install-doc targets, and clean targets. `bison` does not have the bootstrap-stage variants in this chunk.
- The chunk begins `configure-cgen`/`maybe-configure-cgen` and reaches `module_srcdir=cgen; \`, but its rule body continues after line 7603.

The file is generated from `Makefile.tpl` by `autogen Makefile.def`; the `@if ...`/`@endif ...` conditionals are generator directives left in this `.in` template, not ordinary GNU make conditionals.

## Control Flow

The primary `all` target has a bootstrap-aware path. Under `gcc-bootstrap`, it initializes `stage_final` to `stage3` when absent and invokes `<stage>-bubble`. Then it runs a recursive make from the top build directory with `r` set to the current build directory and `s` set to `$(srcdir)`. If `stage_last` exists, it derives `TFLAGS` from the recorded stage and builds `all-host all-target` with target flags. Otherwise it builds `all-host all-target` with `PGO_BUILD_GEN_FLAGS_TO_PASS`; when `pgo-build` is enabled it then runs PGO training checks, cleans, and rebuilds with profile-use flags.

Aggregate host/target/documentation/install/clean targets are dependency fan-outs. For example, `configure-host` depends on many `maybe-configure-*` host modules, while `configure-target` depends on `maybe-configure-target-*` libraries. Documentation and clean dispatchers set `r` and `s`, then recurse into `*-host` and `*-target` aggregate targets with `RECURSE_FLAGS_TO_PASS`.

Build-machine module configure rules share a template:

1. Optionally depend on `stage_current` for bootstrap builds.
2. Skip if `$(BUILD_SUBDIR)/<module>/Makefile` already exists.
3. Create the build subdirectory with `mkinstalldirs`.
4. Export `BUILD_EXPORTS`.
5. Compute `topdir` from absolute or relative `$(srcdir)`.
6. Run `<srcdir>/<module>/configure` with `BUILD_CONFIGARGS`, `--build=$(build_alias)`, `--host=$(build_alias)`, and `--target=$(target_alias)`.

Build-machine `all-build-*` rules recurse into `$(BUILD_SUBDIR)/<module>` with `BASE_FLAGS_TO_PASS`, `EXTRA_BUILD_FLAGS`, and a per-module `TARGET-build-<module>` defaulting to `all`.

Host module non-stage configure rules follow the same shape but use `$(HOST_SUBDIR)`, `HOST_EXPORTS`, `HOST_CONFIGARGS`, `--host=$(host_alias)`, and `--target=$(target_alias)`. Non-stage `all-*` recurses into `$(HOST_SUBDIR)/<module>` with `BASE_FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, and `STAGE1_FLAGS_TO_PASS`.

Bootstrap host module rules for `bfd`, `opcodes`, and `binutils` add a stage guard such as `@[ $(current_stage) = stage2 ] || $(MAKE) stage2-start`, set stage-specific `TFLAGS`, export either `HOST_EXPORTS` alone for stage1 or `HOST_EXPORTS` plus `POSTSTAGE1_HOST_EXPORTS` for later stages, configure with stage-specific `CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, and `STAGE*_CONFIGURE_FLAGS`, and build with corresponding `STAGE*_CFLAGS`, `STAGE*_CXXFLAGS`, `STAGE*_GENERATOR_CFLAGS`, `STAGE*_TFLAGS`, and either `STAGE1_FLAGS_TO_PASS` or `POSTSTAGE1_FLAGS_TO_PASS`. `stageautoprofile` prepends `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` to the recursive make command; `stageautofeedback` passes `PERF_DATA=perf.data`.

Documentation/tag/install-doc and clean targets for host modules first check for an existing `./<module>/Makefile`, export host variables, convert `EXTRA_HOST_FLAGS` entries into shell exports via `eval` and `sed`, then run the matching submake target. Install targets depend on `installdirs`.

## State and Variables

The opening section defines autoconf-substituted triplets and install directories: build/host/target aliases and canonical triplets, `prefix`, `exec_prefix`, `bindir`, `libdir`, `includedir`, `mandir`, `docdir`, and related paths. It also defines `srcdir`, `VPATH`, program transform rules, installation commands, and maintainer mode flags.

Important environment macro state:

- `BASE_EXPORTS` exports common generator tools such as `FLEX`, `BISON`, `M4`, `SED`, `AWK`, and `MAKEINFO`.
- `BUILD_EXPORTS` maps build-machine tools and flags into canonical tool names for build subdirectories.
- `HOST_EXPORTS` exports host compiler/tool variables and target tool variables needed by GCC's hybrid host/target configuration.
- `POSTSTAGE1_HOST_EXPORTS` rewrites host compilers to use previous-stage `xgcc`, `xg++`, `gdc`, `ga68`, and `gnatbind`, and switches to post-stage1 link flags/libs.
- `BASE_TARGET_EXPORTS`, `RAW_CXX_TARGET_EXPORTS`, and `NORMAL_TARGET_EXPORTS` prepare target-library compiler environments.

Flag-passing state:

- `BASE_FLAGS_TO_PASS` is the broad recursive make contract: install paths, build tools, host and target compiler variables, language flags, stage flags, `CONFIG_SHELL`, `MAKEINFO`, and optional `LSAN_OPTIONS`.
- `EXTRA_HOST_FLAGS`, `FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_GCC_FLAGS`, and `GCC_FLAGS_TO_PASS` specialize recursive make variables for host modules, target modules, and GCC itself.
- `CXX_FOR_TARGET_FLAG_TO_PASS` conditionally suppresses passing an unconfigured `CXX_FOR_TARGET` when the target libstdc++ generator marks it with `-funconfigured-`.
- `STAGE1_FLAGS_TO_PASS` forwards shell-expanded `LDFLAGS` and `HOST_LIBS`; `POSTSTAGE1_FLAGS_TO_PASS` forwards previous-stage compiler selections and LTO flags.

Bootstrap and optimization state:

- `BOOT_CFLAGS`, `BOOT_LDFLAGS`, `BOOT_ADAFLAGS`, `STAGE*_CFLAGS`, `STAGE*_CXXFLAGS`, `STAGE*_TFLAGS`, and `STAGE*_CONFIGURE_FLAGS` define the compiler bootstrap stages.
- Stage1 enables configured languages/checking and disables coverage and build format warnings. Later stages use `-fno-checking` or `-fchecking=1` to balance build speed and validation.
- PGO state includes `PGO_BUILD_GEN_FLAGS_TO_PASS`, filtered `PGO_BUILD_TRAINING_*FLAGS`, `PGO_BUILD_TRAINING_MFLAGS=-i`, `PGO_BUILD_USE_FLAGS_TO_PASS`, and `PGO_BUILD_TRAINING` over `binutils gas gdb ld sim`.
- AutoFDO state includes `AUTO_PROFILE`, `STAGEautoprofile_*`, `STAGEautofeedback_*`, and `PERF_DATA=perf.data` in auto-feedback stage rules.

Path state:

- `TARGET_LIB_PATH` concatenates optional target runtime library `.libs` directories and `HOST_LIB_PATH_gcc`.
- `HOST_LIB_PATH` concatenates optional GMP, MPFR, MPC, and ISL library paths.
- Runtime path exports normalize colon-separated paths with `sed` and export the configured `RPATH_ENVVAR`.

## Dependencies

External configure-time substitutions are central: nearly every variable uses `@...@` placeholders from `configure`, including tool paths, triplets, subdirectory lists, config args, plugin options, PGO flags, and stage options.

Shell/tool dependencies include `$(SHELL)`, `sed`, `pwd` through `PWD_COMMAND`, `mkinstalldirs`, `install` tools, `ln -s`, `find`, recursive `$(MAKE)`, `autoconf`-generated subdirectory `configure` scripts, and GCC helper scripts under `contrib/` and `gcc/config/$(cpu_type)/`.

Module dependencies are encoded through `maybe-*` targets and generator conditionals. This chunk references many host and target modules that are implemented later in the file, including target libraries whose generated rules are outside the chunk. For `do-info`, `maybe-all-texinfo` is an explicit prerequisite so `makeinfo` can be built before info generation.

Install/check/reporting dependencies:

- `install` and `install-strip` depend on `installdirs` and recurse through host/target install aggregates.
- `install.all` conditionally calls `gcc install-headers` if `./gcc/Makefile` exists.
- `warning.log` depends on `build.log` and uses `contrib/warn_summary`.
- `mail-report*.log` run `contrib/test_summary`.
- `dir.info` depends on `do-install-info` and optionally uses `texinfo/gen-info-dir`.

## Risks and Edge Cases

- This generated makefile relies on exact shell quoting. Values containing spaces or shell metacharacters can break `eval`, `sed`, recursive make command lines, or exported compiler paths.
- `BASE_FLAGS_TO_PASS` is very long. The comments acknowledge command-line length pressure by using delayed `$$` expansion in target flags, but large configure arguments or paths can still stress platform command-line limits.
- The `CXX_FOR_TARGET` suppression logic depends on grepping for ` -funconfigured-`; malformed or differently marked compiler wrappers may be passed too early or omitted when needed.
- Many targets skip work when a subdirectory `Makefile` exists. Stale or partially configured subdirectories can therefore suppress reconfiguration.
- Bootstrap stage rules depend on `current_stage`, `stage_current`, and `stage*-start` targets defined elsewhere. Incorrect stage state can build in the wrong directory or with the wrong compiler.
- PGO training uses `-i`, intentionally ignoring check failures. That is useful for profile collection but can hide real regressions during the training phase.
- `local-distclean` removes broad directories such as `$(TARGET_SUBDIR)`, `$(BUILD_SUBDIR)`, and `$(HOST_SUBDIR)` when they are not `.`, plus `config.cache` files under the tree. This is expected for distclean but destructive if these variables are misconfigured.
- RPATH/PATH manipulation uses string cleanup with `sed`; incorrect `RPATH_ENVVAR`, `HOST_LIB_PATH`, or `TARGET_LIB_PATH` can affect which freshly built libraries and tools are loaded during recursive builds.
- Documentation and clean targets test `[ -f ./<module>/Makefile ]` while recursing into `$(HOST_SUBDIR)/<module>`. This is fine when `HOST_SUBDIR=.` but can be a mismatch for non-dot host subdirectories.

## Unresolved Cross-Chunk References

- `configure-cgen` starts at line 7582 and is incomplete at line 7603. The next chunk must finish its configure invocation and cover the rest of the `cgen` target family.
- The aggregate target lists reference many `maybe-*` rules whose concrete rule bodies are outside this chunk, including most host modules after `cgen` and all target-library module rules.
- Bootstrap orchestration targets and variables such as `stage_current`, `current_stage`, `stage1-start`, `stage2-start`, `<stage>-bubble`, `stage_last`, `stage_final`, `unstage`, `LTO_EXPORTS`, and `LTO_FLAGS_TO_PASS` are used here but not defined in this chunk.
- Dependency ordering among modules beyond fan-out aggregates is mostly outside this chunk; later generated dependency sections likely add serialization and inter-module requirements.
- Target-library configure/build/check/install implementations are referenced by aggregate targets but not present in this chunk.


### chunk_0619adf54af7_0002 lines 7604-15498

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


### chunk_27b1c6f70568_0003 lines 15499-23389

# Chunk Research: chunk_27b1c6f70568_0003

Source path: `sources/gcc/Makefile.in`
Line range: 15499-23389

## Scope

This chunk is generated top-level Makefile template logic for host-side GCC/binutils support modules. It starts in the middle of the `mpfr` maintenance target family, contains complete target families for `mpc`, `isl`, `gold`, `gprof`, `gprofng`, `gettext`, `tcl`, `itcl`, and `ld`, and ends after the beginning of the `libbacktrace` family. The visible code is build orchestration rather than compiler implementation: it creates module build directories, runs subdirectory `configure` scripts, delegates `make` targets, and wires those targets into bootstrap stage targets.

The chunk is highly repetitive and appears generated from a module template. The important behavior is in the differences between modules: bootstrap versus non-bootstrap handling, extra configure flags, explicit unsupported documentation targets, verbose `isl` builds, install-bearing tool modules, and stage-specific profiling hooks.

## APIs and Targets

- The chunk exposes phony make targets for module lifecycle operations. Each module generally has `maybe-configure-*`, `configure-*`, `maybe-all-*`, `all-*`, `maybe-check-*`, `check-*`, `maybe-install-*`, `install-*`, `maybe-install-strip-*`, `install-strip-*`, documentation targets (`info`, `dvi`, `pdf`, `html`, `TAGS`, and install variants), `installcheck`, and clean variants (`mostlyclean`, `clean`, `distclean`, `maintainer-clean`).
- `mpfr` is only partially visible in this chunk. Lines 15499-15614 finish `installcheck-mpfr` and define `mostlyclean-mpfr`, `clean-mpfr`, `distclean-mpfr`, and `maintainer-clean-mpfr`.
- `mpc` is complete in this chunk, from `configure-mpc` at line 15618 through `maintainer-clean-mpc` at line 16729. It configures `module_srcdir=mpc` with `--disable-shared`, `@extra_mpc_gmp_configure_flags@`, `@extra_mpc_mpfr_configure_flags@`, `@host_libs_picflag@`, and `--disable-maintainer-mode`.
- `isl` is complete, from line 16755 through line 17888. It configures `module_srcdir=isl` with `--disable-shared`, `@extra_isl_gmp_configure_flags@`, and `@host_libs_picflag@`. Its build, check, clean, and documentation delegations pass `V=1`.
- `gold` is complete, from line 17892 through line 19028. It configures `module_srcdir=gold`, supports bootstrap stage targets, and has real `install-gold` and `install-strip-gold` targets that depend on `installdirs`.
- `gprof` and `gprofng` are complete non-stage module families in this chunk, at lines 19032-19496 and 19500-19964 respectively. They use `@: $(MAKE); $(unstage)` before configure/build/check/install/doc/clean recipes, indicating these targets deliberately leave bootstrap staging context before delegating.
- `gettext` is complete, from line 19968 through line 20962. It configures `module_srcdir=gettext/gettext-runtime` with `--disable-shared --disable-threads --disable-java --disable-csharp --with-pic --disable-libasprintf`. Its `install-*` targets are empty, and its `info`, `dvi`, `pdf`, `html`, `TAGS`, and install-documentation targets are explicitly empty because this runtime subtree does not support them.
- `tcl` is complete, from line 20966 through line 21415. It is non-stage in this chunk, uses `@: $(MAKE); $(unstage)`, has real install targets, and defines `mostlyclean-tcl` as empty because Tcl does not support `mostlyclean`.
- `itcl` is complete, from line 21419 through line 21883. It mirrors the non-stage Tcl-style target family with real install targets and delegated documentation/clean targets.
- `ld` is complete, from line 21887 through line 23023. It configures `module_srcdir=ld`, supports bootstrap stage targets, and has real `install-ld` and `install-strip-ld` targets that depend on `installdirs`.
- `libbacktrace` begins at line 23027. This chunk includes `configure-libbacktrace`, all visible stage configure targets through `configure-stageautofeedback-libbacktrace`, `all-libbacktrace`, and the start of `all-stage1-libbacktrace`/`clean-stage1-libbacktrace`; the stage1 recipe continues outside the requested range.

## Control Flow

- Each module is guarded by template conditionals such as `@if mpc`, `@if mpc-bootstrap`, and `@if gcc-bootstrap`. The `maybe-*` targets are inert stubs unless the corresponding conditional adds the real dependency, e.g. `maybe-configure-mpc: configure-mpc`.
- For bootstrap-aware modules (`mpc`, `isl`, `gold`, `gettext`, `ld`, and the visible part of `libbacktrace`), `configure-*` and `all-*` targets can depend on `stage_current` under `@if gcc-bootstrap`. Per-stage targets first ensure `$(current_stage)` matches the requested stage or invoke `$(MAKE) <stage>-start`.
- Configure recipes follow one common flow: export `r` and `s` as build/source root paths, skip if `$(HOST_SUBDIR)/<module>/Makefile` already exists, create the module directory with `mkinstalldirs`, enter the module build directory, compute `topdir` differently for absolute versus relative `$(srcdir)`, set `module_srcdir`, and execute the module's `configure` script with build/host/target aliases plus module-specific flags.
- Stage configure recipes add stage flags and exports. Stage 1 uses `$(HOST_EXPORTS)` and stage1 C/C++ flags; later stages also add `$(POSTSTAGE1_HOST_EXPORTS)`, `--with-build-libsubdir=$(HOST_SUBDIR)`, and the relevant `$(STAGE*_CONFIGURE_FLAGS)`.
- `all-stage*` targets delegate into the module build directory with stage-specific `CFLAGS`, `GENERATOR_CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, target flags, `$(EXTRA_HOST_FLAGS)`, and either `$(STAGE1_FLAGS_TO_PASS)` or `$(POSTSTAGE1_FLAGS_TO_PASS)`.
- `clean-stage*` targets branch on `$(current_stage)`: if already in that stage, they require `$(HOST_SUBDIR)/<module>/Makefile`; otherwise they check for `$(HOST_SUBDIR)/stageX-<module>/Makefile`, run `<stage>-start`, then delegate `make clean` in `$(HOST_SUBDIR)/<module>`.
- Documentation and maintenance targets generally check `[ -f ./<module>/Makefile ] || exit 0`, export host variables, convert `$(EXTRA_HOST_FLAGS)` into environment assignments with `sed`/`eval`, print `Doing <target> in <module>`, and delegate the named target to `$(HOST_SUBDIR)/<module>`.
- Stage autoprofile builds run `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before `$(MAKE)` for modules that support staged builds. Stage autofeedback builds pass `PERF_DATA=perf.data`.

## State and Variables

- The main persistent state is the presence or absence of subdirectory `Makefile` files under `$(HOST_SUBDIR)`. Configure targets are idempotent because they exit early if the module Makefile exists.
- Build-directory state is organized by `$(HOST_SUBDIR)` and by bootstrap stage names such as `stage1-<module>`. The visible recipes assume `<stage>-start` switches or prepares the active `$(HOST_SUBDIR)/<module>` view.
- The recipes rely on exported shell variables `r` and `s`, where `r` is the top build directory and `s` is the top source directory.
- Toolchain state is passed through `$(HOST_EXPORTS)`, `$(EXTRA_HOST_EXPORTS)`, `$(POSTSTAGE1_HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(EXTRA_BOOTSTRAP_FLAGS)`, and stage-specific flag variables.
- Documentation/clean recipes explicitly pass tool variables such as `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC` into sub-makes.
- Install state is externally defined by `installdirs` for modules with real install targets (`gold`, `gprof`, `gprofng`, `tcl`, `itcl`, and `ld`). `mpc`, `isl`, and `gettext` have empty install/install-strip targets in this range.

## Dependencies

- All module recipes depend on GNU make semantics, shell execution, `$(SHELL)`, `$(MAKE)`, `$(PWD_COMMAND)`, `sed`, `cd`, and the `mkinstalldirs` script under `$(srcdir)`.
- Configure recipes depend on module source trees and their configure scripts: `mpc/configure`, `isl/configure`, `gold/configure`, `gprof/configure`, `gprofng/configure`, `gettext/gettext-runtime/configure`, `tcl/configure`, `itcl/configure`, `ld/configure`, and `libbacktrace/configure`.
- Template conditionals such as `@if mpc`, `@if ld-bootstrap`, and `@endif` are resolved outside this chunk by the Makefile generation/configuration process. Their correctness determines which targets exist in the final build.
- Bootstrap behavior depends on targets and variables defined elsewhere: `stage_current`, `stage1-start`, `stage2-start`, `stage3-start`, `stage4-start`, `stageprofile-start`, `stagetrain-start`, `stagefeedback-start`, `stageautoprofile-start`, `stageautofeedback-start`, `current_stage`, `STAGE*_*FLAGS`, and `POSTSTAGE1_*`.
- Module-specific configure substitutions are supplied by configuration machinery outside this chunk, including `@extra_mpc_gmp_configure_flags@`, `@extra_mpc_mpfr_configure_flags@`, `@extra_isl_gmp_configure_flags@`, and `@host_libs_picflag@`.

## Risks

- The chunk starts and ends mid-module, so local review cannot confirm the full `mpfr` or `libbacktrace` target families. This matters because generated target families rely on consistent pairs of `maybe-*`, concrete targets, and conditionals.
- A stale subdirectory `Makefile` suppresses reconfiguration. This is intentional, but changes in configure flags, stage flags, or source paths can be missed unless higher-level clean/distclean logic removes the old file.
- The `topdir` computation for relative `$(srcdir)` uses `sed` path rewriting. Directory names with unusual characters or path forms not covered by the absolute-path case could produce an invalid source path.
- The documentation/clean recipes evaluate `$(EXTRA_HOST_FLAGS)` with `eval` after a `sed` transform. This is inherited generator behavior, but malformed flag values with shell metacharacters or embedded quoting could alter the environment unexpectedly.
- `isl` forces `V=1` in many delegations while most other modules do not. This affects log volume and may mask assumptions in tests or scripts that parse output.
- Empty install/documentation targets for `mpc`, `isl`, and `gettext` are semantically meaningful. A caller expecting artifacts from `install-mpc`, `install-isl`, or gettext documentation targets will silently get no work from these recipes.
- Autoprofile/autofeedback targets assume `$(AUTO_PROFILE)`, `$(cpu_type)`, and `perf.data` are valid in the module context. Missing scripts or missing profile data would fail only when those specialized stages are built.
- Non-stage modules using `$(unstage)` depend on that macro doing the right thing before entering subdirectories. Its definition is outside this chunk, so this slice cannot prove how staging is unwound.

## Unresolved Cross-Chunk References

- The declaration and earlier recipe body for `installcheck-mpfr`, plus the configure/build/check/install/documentation targets for `mpfr`, are before line 15499.
- The rest of `all-stage1-libbacktrace`, later staged build targets, check/install/documentation/clean targets, and the closing conditionals for `libbacktrace` are after line 23389.
- Definitions of the template conditionals (`@if <module>`, `@if <module>-bootstrap`, `@if gcc-bootstrap`) and the generator that expands them are outside this chunk.
- Definitions of `HOST_SUBDIR`, `HOST_EXPORTS`, `POSTSTAGE1_HOST_EXPORTS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `EXTRA_HOST_EXPORTS`, `EXTRA_BOOTSTRAP_FLAGS`, `HOST_CONFIGARGS`, build/host/target aliases, `unstage`, `installdirs`, and all `STAGE*` variables are outside this chunk.
- The actual module configure scripts and subdirectory Makefiles are external to this file; this chunk only delegates into them.
- Higher-level aggregate targets such as `all-host`, `check-host`, `install-host`, and the full bootstrap stage orchestration are outside this chunk but consume many of the phony targets defined here.


### chunk_6dbfb374a23d_0004 lines 23390-30417

# Chunk Research: chunk_6dbfb374a23d_0004

Source path: `sources/gcc/Makefile.in`
Line range: 23390-30417

## Scope

This chunk is generated top-level make orchestration for host-side GCC support libraries. It begins in the middle of the `libbacktrace` bootstrap block and continues through complete blocks for `libcpp`, `libcody`, `libdecnumber`, `libgui`, `libiberty`, and `libiberty-linker-plugin`, then ends inside staged `libiconv` configure rules.

The visible Makefile "API" is a large set of public phony targets:

- Module configure targets: `configure-<module>`, `maybe-configure-<module>`, and staged variants such as `configure-stage1-libcpp`.
- Module build targets: `all-<module>`, `maybe-all-<module>`, and staged variants such as `all-stage3-libiberty`.
- Module clean targets: `clean-stageN-<module>`, `maybe-clean-stageN-<module>`, and normal `mostlyclean`, `clean`, `distclean`, `maintainer-clean`.
- Check and install targets: `check-<module>`, `install-<module>`, `install-strip-<module>`, `installcheck-<module>`.
- Documentation/tag targets: `info`, `dvi`, `pdf`, `html`, `TAGS`, and corresponding `install-*` variants, with module-specific no-op exceptions.

## Modules Covered

`libbacktrace` is already in progress at the chunk start. The visible part covers staged `all`/`clean` targets for stage 2 through stage autofeedback, then normal `check`, install, documentation, and clean-family targets.

`libcpp`, `libcody`, `libdecnumber`, `libiberty`, and `libiberty-linker-plugin` are bootstrap-capable modules in this range. Each follows the same generated pattern: configure once per stage, build for each stage, clean for each stage, then expose normal top-level module operations.

`libgui` is visible as a non-bootstrap host module in this chunk. It has configure, all, check, install, install-strip, documentation, install-documentation, installcheck, and clean-family targets, but no stage-specific bootstrap target family.

`libcody` has explicit no-op normal install and documentation targets for unsupported operations: `install-libcody`, `install-strip-libcody`, `info-libcody`, `dvi-libcody`, `pdf-libcody`, `html-libcody`, `TAGS-libcody`, and several `install-*` documentation targets. It still delegates `check`, `installcheck`, and clean-family operations to its subdirectory makefile.

`libiberty-linker-plugin` is special: it builds in `$(HOST_SUBDIR)/libiberty-linker-plugin`, but sets `module_srcdir=libiberty` and configures from the `libiberty` source tree. Its configure and make invocations add `@extra_host_libiberty_configure_flags@`, `--disable-install-libiberty`, `@extra_linker_plugin_flags@`, and `@extra_linker_plugin_configure_flags@`.

`libiconv` starts near the end. The visible portion covers normal `configure-libiconv` and staged configure targets through the beginning of `configure-stagetrain-libiconv`; the chunk cuts off before that rule completes.

## Control Flow

Most module blocks use Automake-style conditional markers such as `@if libcpp`, `@if libcpp-bootstrap`, and `@endif libcpp`. A `maybe-*` target is first declared empty, then conditionally given a dependency on the real target when the module is enabled. This lets aggregate top-level targets depend on `maybe-*` names without needing to know whether a module is configured in.

Bootstrap-aware modules additionally wire staged module targets into aggregate stage targets:

- `all-stageN: all-stageN-<module>`
- `clean-stageN: clean-stageN-<module>`
- `all-stageprofile`, `all-stagetrain`, `all-stagefeedback`, `all-stageautoprofile`, and `all-stageautofeedback` likewise receive module dependencies.

Each staged configure rule first ensures the active build tree is switched to the requested stage:

- `@[ $(current_stage) = stageN ] || $(MAKE) stageN-start`

Then it creates the host module build directory, exits early if a `Makefile` already exists, exports host and stage compiler flags, computes `topdir` from `$(srcdir)`, sets `module_srcdir`, and invokes the module `configure` script with build/host/target aliases and stage configure flags.

Each staged all rule depends on its matching staged configure rule, ensures the stage is current, exports root/source paths as `r` and `s`, sets `TFLAGS`, enters the module build directory, and runs sub-`make` with `$(BASE_FLAGS_TO_PASS)`, stage-specific `CFLAGS`, `GENERATOR_CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, target compiler flags, extra host flags, and the stage target variable.

Each staged clean rule checks whether the appropriate module Makefile exists in the current or staged build directory, starts the stage when needed, enters `$(HOST_SUBDIR)/<module>`, and runs sub-`make clean` with stage pass-through flags.

Normal check/install/doc/clean rules generally call `$(unstage)` first where needed, export `r` and `s`, apply `$(HOST_EXPORTS)` and sometimes `$(EXTRA_HOST_EXPORTS)`, then run a sub-`make` in the host module directory. Documentation and clean-family rules usually guard with `[ -f ./<module>/Makefile ] || exit 0`.

## State and Variables

Key state variables visible in this chunk:

- `current_stage` selects whether a stage start rule must run.
- `HOST_SUBDIR` names the active host build subdirectory. Clean rules also check stage-named sibling directories such as `stage2-libcpp`.
- `srcdir`, `PWD_COMMAND`, `r`, and `s` provide absolute or relative source/build roots to recursive make and configure.
- `TARGET-<module>` is normally `all`; `TARGET-stage...-<module>` aliases the module target for staged invocations.
- `STAGE1_*`, `STAGE2_*`, `STAGE3_*`, `STAGE4_*`, `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, and `STAGEautofeedback_*` drive compiler flags, generator flags, TFLAGS, and configure flags.
- `POSTSTAGE1_HOST_EXPORTS` and `POSTSTAGE1_FLAGS_TO_PASS` apply to stages after stage 1.
- `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, and `LIBCFLAGS_FOR_TARGET` are forwarded even though these are host-library rules.
- `AUTO_PROFILE`, `cpu_type`, and `PERF_DATA=perf.data` are used by autoprofile/autofeedback stages.
- Autoconf substitution tokens such as `@extra_host_libiberty_configure_flags@`, `@extra_linker_plugin_flags@`, `@extra_linker_plugin_configure_flags@`, and `@host_libs_picflag@` remain unresolved in the template.

## Dependencies

The chunk depends on top-level targets and variables defined outside the range: `stage_current`, all `stage*-start` targets, `installdirs`, `$(unstage)`, `$(HOST_EXPORTS)`, `$(EXTRA_HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_BOOTSTRAP_FLAGS)`, `$(HOST_CONFIGARGS)`, aliases for build/host/target triplets, and module enablement conditionals.

Every module configure rule depends on the module source directory having a `configure` script under `$$s/<module_srcdir>/configure`. For `libiberty-linker-plugin`, the source directory is intentionally `libiberty`, not `libiberty-linker-plugin`.

Recursive make targets depend on generated subdirectory `Makefile`s and the standard make targets supported by each module. The chunk shows exceptions where unsupported targets are represented as explicit no-ops, especially for `libcody` and `TAGS-libdecnumber`.

## Risks and Edge Cases

The range is generated and highly repetitive. A small template change affects many targets, so inconsistencies can be subtle. Visible examples of intentional variation include `libcody` no-op targets, `libgui` using `$(unstage)` in more normal targets, `libiberty-linker-plugin` using a different source directory from its build directory, and `libiconv` adding `--disable-shared @host_libs_picflag@`.

Configure rules exit early when a module Makefile exists. This avoids repeated configuration but means changed configure flags may not take effect until the relevant subdirectory is cleaned.

The staged clean rules test for stage-specific Makefiles before calling `stage*-start`, but then clean `$(HOST_SUBDIR)/<module>` after the stage switch. Correctness depends on the broader stage-switch machinery mapping `$(HOST_SUBDIR)` consistently.

Documentation and clean-family rules parse `$(EXTRA_HOST_FLAGS)` with `eval` and `sed`. Values containing unusual shell quoting, embedded newlines, or unexpected `=` placement could be fragile.

Autoprofile stages execute `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before recursive make, while autofeedback stages pass `PERF_DATA=perf.data`. These depend on profile scripts/data outside this chunk and on the current working directory inside the module build tree.

## Unresolved Cross-Chunk References

The chunk begins mid-rule for `libbacktrace`; the start of the `all-stage1-libbacktrace` or neighboring bootstrap block is in the preceding chunk. That earlier context defines the target header and the initial recipe lines immediately before line 23390.

The chunk ends inside `configure-stagetrain-libiconv`. Later lines must complete that configure invocation and likely define the remaining `libiconv` staged configure, staged all/clean, check, install, documentation, and clean-family targets.

The conditional markers (`@if module`, `@endif module`) are generator/template syntax resolved by GCC's top-level configure machinery; the generating source and the complete module enablement list are outside this line range.


### chunk_8d1041ee0b19_0005 lines 30418-39054

# Chunk Research: chunk_8d1041ee0b19_0005

Source path: `sources/gcc/Makefile.in`

Line range: 30418-39054

## Scope and Boundary Notes

This chunk is a generated top-level GCC `Makefile.in` region for host-side subdirectories. It starts in the tail of a `libiconv` bootstrap configure recipe from the previous chunk, then covers the remainder of `libiconv`, a long sequence of ordinary host modules, the full `zlib` bootstrap block, and ends partway through the `c++tools` auxiliary target block. The visible modules are:

- `libiconv`
- `m4`
- `readline`
- `sid`
- `sim`
- `texinfo`
- `zlib`
- `gnulib`
- `gdbsupport`
- `gdbserver`
- `gdb`
- `expect`
- `guile`
- `tk`
- `libtermcap`
- `utils`
- `c++tools` partially, through the beginning of `install-info-c++tools`

All APIs in this chunk are make targets, phony aliases, and make variables generated behind autoconf-style conditionals such as `@if zlib`, `@if zlib-bootstrap`, and `@if gcc-bootstrap`.

## Exposed Make Targets and APIs

The primary API surface is a repeated target family for each host module:

- `maybe-configure-<module>` and `configure-<module>`
- `maybe-all-<module>` and `all-<module>`
- `maybe-check-<module>` and `check-<module>`
- `maybe-install-<module>` and `install-<module>`
- `maybe-install-strip-<module>` and `install-strip-<module>`
- documentation and metadata targets: `maybe-info-*`, `info-*`, `maybe-dvi-*`, `dvi-*`, `maybe-pdf-*`, `pdf-*`, `maybe-html-*`, `html-*`, `maybe-TAGS-*`, `TAGS-*`
- installation variants for generated docs: `maybe-install-info-*`, `install-info-*`, `maybe-install-dvi-*`, `install-dvi-*`, `maybe-install-pdf-*`, `install-pdf-*`, `maybe-install-html-*`, `install-html-*`
- validation and cleanup targets: `maybe-installcheck-*`, `installcheck-*`, `maybe-mostlyclean-*`, `mostlyclean-*`, `maybe-clean-*`, `clean-*`, `maybe-distclean-*`, `distclean-*`, `maybe-maintainer-clean-*`, `maintainer-clean-*`

For ordinary modules, `configure-<module>` creates `$(HOST_SUBDIR)/<module>`, computes the absolute or relative `topdir` for `$(srcdir)`, sets `module_srcdir=<module>`, and invokes `$$s/$$module_srcdir/configure` with `$(HOST_CONFIGARGS)`, `--build=${build_alias}`, `--host=${host_alias}`, and `--target=${target_alias}`. `all-<module>` depends on `configure-<module>`, enters `$(HOST_SUBDIR)/<module>`, and runs `$(MAKE)` with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(STAGE1_FLAGS_TO_PASS)`, and `$(TARGET-<module>)`, where the visible default is usually `TARGET-<module>=all`.

`install-*` and `install-strip-*` are public install entry points. They depend on `installdirs`, run `$(unstage)`, export host variables, enter the module build directory, and invoke `$(MAKE) $(FLAGS_TO_PASS) install` or `install-strip`.

The documentation, tag, installcheck, and cleanup targets are make-level wrappers around matching subdirectory targets. They usually depend on `configure-<module>` and, for doc installation, on the relevant doc-producing target. Before entering the subdirectory they check for a generated Makefile such as `./m4/Makefile` or `./utils/Makefile`, export `$(HOST_EXPORTS)`, expand `$(EXTRA_HOST_FLAGS)` through a shell `eval`, and pass core tool variables (`AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`) into the recursive make.

## Module-Specific Behavior

`libiconv` is already in progress at the chunk boundary. This chunk contains bootstrap configure targets for `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, then `all-libiconv`, staged `all-*` and `clean-*` targets for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, followed by normal check/install/doc/clean wrappers. `libiconv` has explicit no-op targets for unsupported `info`, `pdf`, `html`, `install-info`, `install-pdf`, and `install-html`. Its `dvi`, `TAGS`, `install-dvi`, `installcheck`, and cleanup targets still recurse into the subdirectory when supported by the subdirectory makefile.

`m4`, `readline`, `sid`, `sim`, `texinfo`, `gnulib`, `gdbsupport`, `gdbserver`, `gdb`, `expect`, `guile`, `tk`, and `utils` follow the ordinary host-module pattern. Their check, doc, installcheck, and cleanup targets mostly recurse into `$(HOST_SUBDIR)/<module>` with the corresponding submake target. `utils` has an explicit empty `check-utils`, so its check API exists but does not recurse.

`zlib` has a fuller bootstrap integration. The normal `configure-zlib` adds `@extra_host_zlib_configure_flags@` and `@host_libs_picflag@` to the configure command. Staged configure targets exist for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`. These set stage-specific `TFLAGS`, `CFLAGS`, `CXXFLAGS`, and `LIBCFLAGS`, use `$(POSTSTAGE1_HOST_EXPORTS)` after stage1, and add `--with-build-libsubdir=$(HOST_SUBDIR)` after stage1. Staged all targets join aggregate targets such as `all-stage1`, `all-stage2`, and so on, and staged clean targets join aggregate `clean-stage*` targets.

`libtermcap` follows the ordinary configure/all/install/doc wrapper pattern but marks `check`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean` as unsupported no-op targets.

`c++tools` starts at line 38830 and is incomplete in this chunk. Visible targets include configure, all, check, install, install-strip, info, dvi, pdf, html, TAGS, and the start of `install-info-c++tools`. `TAGS-c++tools` is explicitly unsupported and no-op. The rest of `install-info-c++tools` and later c++tools targets belong to the next chunk.

## Control Flow

Conditional inclusion is controlled by generated `@if`/`@endif` blocks. When a module conditional is false, the corresponding `maybe-*` target remains an empty phony placeholder; when true, `maybe-*` depends on the concrete target. Under `@if gcc-bootstrap`, normal configure/all targets also depend on `stage_current`, coupling host-library work to the active bootstrap stage.

The common configure flow is:

1. Optionally unstage with `@: $(MAKE); $(unstage)` for non-bootstrap modules.
2. Capture current build directory in `r` and source directory in `s` using `${PWD_COMMAND}`.
3. Skip if the target subdirectory already has a `Makefile`.
4. Create `$(HOST_SUBDIR)/<module>` with `$(SHELL) $(srcdir)/mkinstalldirs`.
5. Export host build variables through `$(HOST_EXPORTS)` and sometimes `$(POSTSTAGE1_HOST_EXPORTS)`.
6. Compute `topdir` from `$(srcdir)`, preserving absolute paths and creating a relative prefix for relative source trees.
7. Invoke the module's `configure` script with build/host/target aliases and module-specific flags.

The common all/check/install/doc/cleanup flow is recursive make delegation. Top-level targets act as orchestration shims; real work is performed in `$(HOST_SUBDIR)/<module>`. Most documentation and cleanup wrappers use `[ -f ./<module>/Makefile ] || exit 0` before recursion, making missing configured subdirectories a non-error.

Staged bootstrap flow for `libiconv` and `zlib` first ensures the requested stage is active by checking `$(current_stage)` and invoking `$(MAKE) <stage>-start` if needed. Stage-specific all targets then run recursive make in the module directory with stage variables. Stage clean targets select the correct build directory by checking whether `$(current_stage)` already matches; otherwise they test the staged directory marker such as `$(HOST_SUBDIR)/stage2-zlib/Makefile` and invoke the relevant `<stage>-start` target before cleaning the active module directory.

## State and Variables

Important state is primarily make and shell state:

- `$(HOST_SUBDIR)` is the root for host-module build directories.
- `$(srcdir)`, `${PWD_COMMAND}`, `r`, `s`, and computed `topdir` determine source/build path resolution.
- `build_alias`, `host_alias`, and `target_alias` are passed to every visible configure script.
- `$(HOST_CONFIGARGS)` carries top-level configure arguments to subconfigures.
- `$(HOST_EXPORTS)` exports host toolchain and environment values into subcommands.
- `$(POSTSTAGE1_HOST_EXPORTS)` is added for post-stage1 bootstrap builds.
- `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(STAGE1_FLAGS_TO_PASS)`, and `$(POSTSTAGE1_FLAGS_TO_PASS)` control recursive make argument propagation.
- Stage variables such as `$(STAGE1_CFLAGS)`, `$(STAGE2_CFLAGS)`, `$(STAGEprofile_CFLAGS)`, `$(STAGEtrain_CFLAGS)`, `$(STAGEfeedback_CFLAGS)`, `$(STAGEautoprofile_CFLAGS)`, `$(STAGEautofeedback_CFLAGS)`, corresponding `CXXFLAGS`, `GENERATOR_CFLAGS`, `TFLAGS`, and `CONFIGURE_FLAGS` define bootstrap compilation and configure behavior.
- Per-module targets such as `TARGET-libiconv`, `TARGET-zlib`, and `TARGET-c++tools` default to `all` and are reused by staged variants.
- `$(current_stage)` governs whether a stage transition target such as `stage2-start` is invoked.
- Subdirectory `Makefile` existence is used as persistent state to skip configure or short-circuit ancillary targets.

## Dependencies

This chunk depends on top-level make definitions and targets outside the line range:

- definitions for `HOST_SUBDIR`, `HOST_EXPORTS`, `HOST_CONFIGARGS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `STAGE*` variables, `POSTSTAGE1_*` variables, `PWD_COMMAND`, `SHELL`, `MAKE`, `unstage`, `installdirs`, and `current_stage`
- aggregate targets such as `all-stage1`, `clean-stage1`, `stage_current`, and all `<stage>-start` targets
- autoconf expansion of conditionals like `libiconv`, `libiconv-bootstrap`, `zlib`, `zlib-bootstrap`, `gcc-bootstrap`, `m4`, `readline`, `sid`, `sim`, `texinfo`, `gnulib`, `gdbsupport`, `gdbserver`, `gdb`, `expect`, `guile`, `tk`, `libtermcap`, `utils`, and `c++tools`
- external helper `$(srcdir)/mkinstalldirs`
- each module's own `configure` script and recursive makefile under the source tree
- configure substitutions such as `@host_libs_picflag@` and `@extra_host_zlib_configure_flags@`
- tool variables exported or passed to recursive make: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`
- `$(cpu_type)` and `$(AUTO_PROFILE)` for `stageautoprofile-libiconv`, which runs `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the recursive make

## Risks and Edge Cases

The recipes rely heavily on generated repetition. A wrong conditional or missing `@endif` can either erase an entire module API or expose targets for unavailable subdirectories. Because `maybe-*` targets are intentionally empty outside conditionals, missing dependencies can appear as successful no-ops.

Configure skipping is based only on `$(HOST_SUBDIR)/<module>/Makefile` existence. If configure inputs or flags change without removing that file, the top-level target will not reconfigure the module. This is especially relevant for stage-specific `libiconv` and `zlib` builds where flags differ per stage but the active directory path remains `$(HOST_SUBDIR)/<module>` after stage setup.

Path computation uses shell `case`, `sed`, and concatenation around `$(srcdir)` and `$(HOST_SUBDIR)`. The recipes handle absolute Unix paths and Windows drive prefixes, but unusual relative paths or spaces in directories may still be fragile because most subcommands are unquoted.

Documentation and cleanup recipes parse `$(EXTRA_HOST_FLAGS)` with shell `eval` after a `sed` rewrite. This preserves the generated Makefile's historical behavior but is sensitive to quoting and shell metacharacters inside flag values.

Staged clean targets depend on marker Makefiles under names such as `stage3-zlib` before invoking `<stage>-start`, then clean in the active module directory. If stage directory naming or stage-switch mechanics differ from these assumptions, a clean target may silently skip or clean the wrong active tree.

Unsupported targets are sometimes explicit no-ops (`libtermcap` clean family, `c++tools` TAGS, some `libiconv` docs), but other modules recurse and trust the subdirectory makefile. Callers cannot infer support only from the presence of a top-level phony target.

The chunk ends mid-recipe for `install-info-c++tools`, so any validation of dependency completion, command body, and final `@endif c++tools` requires the next chunk.

## Unresolved Cross-Chunk References

- The chunk begins with the final line of a `libiconv` configure recipe and `@endif libiconv-bootstrap`; the corresponding target start and earlier stage configure targets are in the previous chunk.
- Definitions for common variables, aggregate stage targets, and conditionals are outside this chunk.
- Earlier chunks likely define the normal `configure-libiconv`, `configure-stage1-libiconv`, `configure-stage2-libiconv`, `configure-stage3-libiconv`, `configure-stage4-libiconv`, `configure-stageprofile-libiconv`, and `configure-stagetrain-libiconv` targets that are prerequisites for visible `libiconv` all-stage targets.
- Later chunks must finish `install-info-c++tools` and the remaining `c++tools` target family after line 39054.
- The final per-file report should reconcile this chunk with neighboring chunks to ensure all generated module families are represented once and to avoid treating boundary fragments as standalone recipes.


### chunk_a06eddbf5ca4_0006 lines 39055-46303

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


### chunk_6c28989171e2_0007 lines 46304-52959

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


### chunk_393d6951ca7f_0008 lines 52960-60286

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


### chunk_658d84919c64_0009 lines 60287-67854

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


### chunk_31db3a873856_0010 lines 67855-70192

# Chunk Research: chunk_31db3a873856_0010

Source path: `sources/gcc/Makefile.in`  
Line range: 67855-70192

## Scope

This chunk is the closing section of GCC's generated top-level `Makefile.in`. It begins in the tail of stage autoprofile teardown, defines the full stage autofeedback lifecycle and public autoprofiled bootstrap entry points, emits a large generated dependency graph between build/host/target modules, then ends with top-level configury regeneration rules and final GNU Make directives.

## APIs and Make Targets

- `stageautoprofile-end` tail, visible at lines 67855-67942, completes the previous chunk's stage cleanup by moving host module directories from active names back to `stageautoprofile-*` and restoring `prev-*` directories to `stage1-*`, then restoring the target subdir and removing `stage_current`.
- `stageautoprofile-bubble` at lines 67943-67955 bubbles rebuilds through stage autoprofile, depending on `stage1-bubble`; it skips when either `stageautoprofile-lean` or `stage1-lean` exists.
- `all-stageautoprofile` and `clean-stageautoprofile` are declared phony at lines 67957-67958, with `do-clean` depending on `clean-stageautoprofile`.
- `distclean-stageautoprofile` at lines 67967-67974 participates in cleanstrap-style cleanup by deleting `stageautoprofile-*` and removing `stage_last` if it names `stageautoprofile`.
- `stageautofeedback-start` at lines 67979-68140 creates/restores per-module stage directories for host modules and the target subdir. It writes `stage_current` and `stage_last` as `stageautofeedback`, creates `$(HOST_SUBDIR)`, moves `stageautofeedback-<module>` into active module names, and moves `stageautoprofile-<module>` into `prev-<module>` unless `stageautoprofile-lean` exists.
- `stageautofeedback-end` at lines 68141-68296 reverses `stageautofeedback-start`: active host modules become `stageautofeedback-<module>`, `prev-<module>` becomes `stageautoprofile-<module>`, the target subdir is similarly restored, and `stage_current` is removed.
- `stageautofeedback-bubble` at lines 68298-68310 depends on `stageautoprofile-bubble`, then conditionally runs `stageautofeedback-start` and `all-stageautofeedback` unless the current or previous stage is lean.
- `all-stageautofeedback`, `clean-stageautofeedback`, and `distclean-stageautofeedback` are declared at lines 68312-68351. `distclean-stageautofeedback` deletes `stageautofeedback-*` and clears `stage_last` if needed.
- Public bootstrap entry points `autoprofiledbootstrap` and `autoprofiledbootstrap-lean` at lines 68321-68342 set `stage_final` to `stageautofeedback`, run `stageautofeedback-bubble`, unstage, set `TFLAGS` from `STAGEautofeedback_TFLAGS`, and build `all-host all-target`. The lean variant passes `LEAN=:` into the bubble.
- `stageprofile-end` at lines 68358-68359 runs `distclean-stagefeedback`, connecting older profile stage cleanup to later feedback stages.
- `stagefeedback-start` at lines 68361-68369 links profile data files from every `prev-*` directory into the corresponding active stage directory, preserving directory structure with `mkinstalldirs` and linking files matching `*.*da`.
- `stage_last` and `stage_current` at lines 68374-68384 are non-phony bootstrap helper targets. `stage_last` ensures stage1 has been bubbled when target libraries need a compiler; `stage_current` either unstages an existing staged build or starts stage1.
- `restrap` at lines 68386-68390 removes stage directories for stage1 target and later stages, then depends on `all`.
- Lines 68393-70156 are mostly generated dependency APIs: `configure-*`, `all-*`, `info-*`, `dvi-*`, `pdf-*`, `html-*`, `install-*`, `install-strip-*`, `check-*`, `distclean-*`, and staged equivalents are given prerequisites across modules.
- GDB/Tk integration variables and targets appear at lines 70146-70151: `CONFIGURE_GDB_TK`, `GDB_TK`, and `INSTALL_GDB_TK` are substituted configure-time values used by `configure-gdb`, `all-gdb`, and `install-gdb`.
- Regeneration targets at lines 70162-70182 define `AUTOGEN`, rebuild `$(srcdir)/Makefile.in` from `Makefile.tpl` and `Makefile.def`, rebuild `Makefile` through `config.status`, recheck `config.status`, and rebuild `configure` with `AUTOCONF`.
- Final GNU Make directives at lines 70188-70190 use `.NOEXPORT:` and clear `MAKEOVERRIDES` so command-line variables are not propagated to submakes.

## Control Flow

The stage lifecycle follows a move-based state-machine pattern. A `*-start` target marks the active stage in `stage_current` and `stage_last`, creates missing stage-specific directories, then swaps saved stage directories into active module names. The matching `*-end` target moves active directories back into stage-specific names and restores the previous stage from `prev-*`. This chunk includes the end of the autoprofile stage and the full autofeedback stage.

Autoprofiled bootstrap control flow is:

1. `autoprofiledbootstrap` or `autoprofiledbootstrap-lean` writes `stageautofeedback` to `stage_final`.
2. It invokes `stageautofeedback-bubble`.
3. `stageautofeedback-bubble` first depends on `stageautoprofile-bubble`, which itself depends on `stage1-bubble`.
4. If no lean sentinel suppresses work, each bubble starts its stage and builds `all-stage<name>`.
5. The bootstrap target unstages and builds final `all-host all-target` with stage autofeedback flags.

Dependency control flow after line 68393 is declarative. The generated graph constrains configure/build/install/check order across modules and stages, with separate conditionals for `gcc-bootstrap`, `gcc-no-bootstrap`, `unless gcc-bootstrap`, and bootstrap-disabled target modules. Repeated staged rules ensure that the same prerequisite relationship exists for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`.

The final configury flow is also declarative: maintainers can regenerate `Makefile.in` from template definitions with `autogen`, regenerate `configure` with `autoconf`, and regenerate the local `Makefile` through `config.status`.

## State and Filesystem Effects

- Stage state files: `stage_current`, `stage_last`, and `stage_final` are written or removed by bootstrap targets. Their values select or record the active/final bootstrap stage.
- Stage directories: `stageautoprofile-*`, `stageautofeedback-*`, `stage1-*`, and `prev-*` are repeatedly moved with `mv`. These moves are the core state transition, not just cleanup.
- Host module directories under `$(HOST_SUBDIR)` are conditionally handled for modules such as `bfd`, `opcodes`, `binutils`, `fixincludes`, `gas`, `gcc`, `gmp`, `mpfr`, `mpc`, `isl`, `gold`, `gettext`, `ld`, `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, `zlib`, `lto-plugin`, `libctf`, `libsframe`, and `libgrust`.
- Target module state is handled through `$(TARGET_SUBDIR)` and stage-prefixed target subdir names.
- Lean sentinel files such as `stageautoprofile-lean`, `stage1-lean`, and `stageautofeedback-lean` alter control flow by allowing missing previous-stage directories or skipping rebuilds.
- `stagefeedback-start` creates directory trees and hard/symbolic links through `$(LN) -f` for profile data files matching `*.*da`, using `find`, `sort`, `sed`, and a subshell.
- Distclean/restrap rules remove whole families of stage directories with `rm -rf`, making stage name patterns part of the persistent build-state contract.

## Dependencies

The chunk depends on Make variables and macros defined elsewhere: `HOST_SUBDIR`, `TARGET_SUBDIR`, `srcdir`, `PWD_COMMAND`, `SHELL`, `MAKE`, `RECURSE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `STAGEautofeedback_TFLAGS`, `stage`, `unstage`, `LN`, `MAINT`, `gdbnlmrequirements`, and substituted placeholders such as `@CONFIGURE_GDB_TK@`, `@GDB_TK@`, `@INSTALL_GDB_TK@`, and `@serialization_dependencies@`.

External tools used directly include `mv`, `rm`, `cat`, `test`, `mkdir`, `find`, `sort`, `sed`, `autogen`, `autoconf`, and `config.status` via `$(SHELL)`.

Major generated dependency groups visible in this chunk include:

- Target libraries on staged or unstaged GCC/libgcc/libatomic/newlib/libgloss/libstdc++ prerequisites.
- GCC on GMP, MPFR, MPC, ISL, binutils, gas, ld, gold, gettext, libiconv, libiberty, libbacktrace, libcpp, libcody, libdecnumber, zlib, build texinfo/bison/flex/fixincludes/libcpp, and optional Rust support.
- Binutils, gas, ld, gold, bfd, opcodes, libctf, libsframe, and gprof/gprofng dependencies on each other and on libiberty/gettext/zlib/build tools.
- GDB-family dependencies among gdb, gdbserver, gdbsupport, gnulib, readline, sim, libtermcap, bfd, opcodes, libdecnumber, libctf, libbacktrace, GMP, MPFR, gettext, and libiconv.
- Tcl/Tk/Expect/Itcl/Sid dependency clusters.
- Language runtime dependencies for libgo, libgm2, libgrust, libga68, libgfortran, libphobos, libsanitizer, libvtv, libitm, libobjc, libgcobol, and libstdc++-v3.

The comments at lines 68529-68534 define the dependency policy: hard dependencies use direct prerequisites, while soft dependencies should use `maybe-*` targets so missing optional modules can be tolerated.

## Risks and Edge Cases

- The stage transitions are destructive directory renames. If interrupted between `mv` operations, the build tree can be left with mixed active, `prev-*`, and stage-prefixed directories.
- The `mv previous || test -f stageautoprofile-lean` pattern tolerates missing previous-stage directories only in lean mode. A misplaced or stale lean sentinel can mask missing build artifacts.
- Distclean and restrap rules use broad globs such as `stageautofeedback-*`, `stagefeedback-*`, and `stageautoprofile-*`; a nonstandard directory with a matching prefix in the build tree would be removed.
- `stagefeedback-start` assumes each `prev-*` entry is a directory suitable for `cd`; if the glob expands to a non-directory or remains literal in an unexpected shell mode, the loop can fail.
- The profile-data relinking pipeline uses generated shell commands from `find | sed | $(SHELL)`. File names with unusual characters, spaces, quotes, or newlines are risky because paths are embedded into shell text.
- Many dependency rules are generated and duplicated across all stages. A missing staged variant can produce stage-specific ordering bugs that are hard to see from one chunk.
- Optional dependency semantics depend on the correctness of `maybe-*` target definitions in earlier chunks. This chunk only consumes those targets.
- The final `.NOEXPORT` and `MAKEOVERRIDES=` change submake environment behavior globally; any target expecting command-line variable propagation would need explicit forwarding through the relevant `*_FLAGS_TO_PASS`.
- Configury regeneration targets are maintainer-oriented and depend on local versions of `autogen`, `autoconf`, and macro files. Regenerating with incompatible tool versions can produce large generated diffs.

## Unresolved Cross-Chunk References

- The beginning of `stageautoprofile-end` is outside this chunk; lines 67855-67942 only show its tail. The full start/end pairing and any earlier stageautoprofile setup must be read in the previous chunk.
- Definitions of `stage1-bubble`, `stageautoprofile-start`, `all-stageautoprofile`, `all-stageautofeedback`, `clean-stage*`, `distclean-stagefeedback`, `stage`, and `unstage` are outside this chunk.
- The conditional markers `@if gcc-bootstrap`, `@if gcc-no-bootstrap`, `@unless gcc-bootstrap`, and module-specific `@if <module>` are generated-template directives whose expansion rules are defined outside this generated section, likely in `Makefile.tpl`/`Makefile.def` and configure-time generation logic.
- `maybe-*` target behavior, including how absent modules become no-ops, is defined earlier in the Makefile. This chunk relies heavily on those targets but does not define them.
- The meaning and provenance of `lang_env_dependencies`, `target-*-bootstrap` conditions, and `@serialization_dependencies@` are not fully visible here.
- Variables substituted by configure, including GDB/Tk placeholders and `@MAINT@`, require configure context from `configure.ac`, generated `config.status`, and earlier Makefile definitions.
- The final file report should merge this chunk with earlier chunks covering module lists, recursive target definitions, bootstrap stage creation, and maybe-target generation to explain the complete top-level build graph.

