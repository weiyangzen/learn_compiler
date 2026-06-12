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
