# Research: sources/binutils-gdb/Makefile.in

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/Makefile.in`
Chunk count: 10

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00001-of-00010_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00002-of-00010_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00003-of-00010_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00004-of-00010_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00005-of-00010_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00006-of-00010_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00007-of-00010_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00008-of-00010_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00009-of-00010_research.md` |
| 10 | 2359296-2440076 | `Docs/researches/chunks/sources/binutils-gdb/Makefile.in/chunk-abeab600c886-00010-of-00010_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-abeab600c886-00001-of-00010`

## `sources/binutils-gdb/Makefile.in`

This chunk is the generated top-level orchestration `Makefile` for the `binutils-gdb` supertree. Its job is not to build one binary directly, but to coordinate configure/build/test/install/clean flows across many subprojects for three machine roles: `build`, `host`, and `target`. The visible portion covers global variable setup, bootstrap/PGO policy, recursive flag/export plumbing, and a large amount of generated per-module recursion for directories like `bfd`, `opcodes`, `binutils`, `bison`, and `cgen`.

**Purpose**
- Centralizes all configure-time substitutions (`@...@`) for paths, toolchain programs, install dirs, triplets, and stage flags.
- Defines the environment passed into sub-configures and sub-makes for `build`, `host`, and `target` trees.
- Implements bootstrap staging (`stage1`..`stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`) and PGO/LTO-related rebuild flows.
- Provides umbrella targets such as `all`, `check`, `install`, `clean`, `distclean`, `info`, `pdf`, `html`, `TAGS`, plus generated per-subdir `maybe-*` wrappers.

**Important symbols / configuration**
- `BUILD_SUBDIR`, `HOST_SUBDIR`, `TARGET_SUBDIR`: separate object roots for tools built for build/host/target systems.
- `BASE_EXPORTS`, `BUILD_EXPORTS`, `HOST_EXPORTS`, `BASE_TARGET_EXPORTS`: the main environment propagation mechanism; they export compilers, binutils tools, flags, shells, and helper programs before recursing.
- `BASE_FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `EXTRA_TARGET_FLAGS`, `GCC_FLAGS_TO_PASS`: command-line variable bundles passed to recursive `$(MAKE)`.
- `STAGE1_*` through `STAGEautofeedback_*`: staged compiler/flag policies. Visible defaults include:
  - `STAGE1_CONFIGURE_FLAGS` disables intermodule optimization, coverage, and build-format warnings.
  - `STAGE1_TFLAGS += -fno-checking`, `STAGE3_* += -fchecking=1`.
  - `STAGEprofile_CFLAGS` adds `-fprofile-generate`; `STAGEfeedback_CFLAGS` adds `-fprofile-use`.
- `PGO_BUILD_*`: separate non-bootstrap PGO flow. Training uses `maybe-check-*` targets and strips risky warning/spec flags from training CFLAGS/CXXFLAGS.
- `RPATH_ENVVAR`, `TARGET_LIB_PATH`, `HOST_LIB_PATH`: runtime library search path composition for executables built during the tree build.
- `CXX_FOR_TARGET_FLAG_TO_PASS`: defensive logic to avoid propagating an unusable `-funconfigured-*` C++ command line before libstdc++ is configured.

**Dependencies visible in the chunk**
- Requires GNU `make` 3.80+ when GCC logic is enabled.
- Heavily depends on Autoconf/Autogen substitution output: almost every tool/path/triplet is `@...@`-supplied.
- Invokes top-level helper scripts/files:
  - `$(srcdir)/mkinstalldirs`
  - `$(srcdir)/contrib/warn_summary`
  - `$(srcdir)/contrib/test_summary`
  - `$(srcdir)/texinfo/gen-info-dir`
  - `contrib/vimrc`, `contrib/clang-format`
- Recurses into many subproject `configure` scripts under directories such as `bfd`, `opcodes`, `binutils`, `bison`, `cgen`, plus many others listed in aggregate targets.

**Integration role**
- This file is the build graph hub for the whole tree. Subdirectories are treated as largely independent projects, but this makefile standardizes how they are configured and with which compilers/flags.
- It also bridges special GCC bootstrap behavior into non-GCC directories: later-stage host builds are fed the previous-stage compiler via `POSTSTAGE1_HOST_EXPORTS`, and target builds get target tool wrappers and library search paths.
- The generated `maybe-*` pattern is the gating mechanism: each subdir action runs only if the corresponding feature macro (`@if bfd`, `@if gcc-bootstrap`, etc.) was enabled when generating the file.

**Risks / sharp edges**
- This file is generated (`Makefile.tpl` + `Makefile.def` via `autogen`), so manual edits here are not source-of-truth edits.
- The recursive environment is large and fragile; mis-set variables like `CC_FOR_TARGET`, `RPATH_ENVVAR`, `HOST_LIBS`, or `*_SUBDIR` can fail later in unrelated subprojects.
- Bootstrap and PGO logic are stateful: files like `stage_final` and `stage_last` affect `all`, and PGO rebuilds explicitly run `clean` between training and feedback phases.
- There is substantial duplication in generated per-module rules; understanding one module pattern (`configure-*`, `all-*`, `check-*`, `install-*`, `clean-*`) is more useful than reading every block.
- Some targets assume native-only behavior, e.g. visible comment in `check-bison`.
- Local clean/distclean rules can remove large build subtrees (`$(TARGET_SUBDIR)`, `$(BUILD_SUBDIR)`, `$(HOST_SUBDIR)`), so they are operationally significant.

**Study notes**
- Read this file in layers:
  1. Global triplet/tool/path substitutions.
  2. Export/flag bundles (`*_EXPORTS`, `*_FLAGS_TO_PASS`).
  3. Stage/PGO policy variables.
  4. Umbrella targets (`all`, `all-host`, `all-target`, `check`, `install`, cleanup).
  5. One generated module family, e.g. `bfd`, to learn the configure/build/check/install template.
- The repeated module blocks are mechanically generated; focus on the variables they consume rather than the repetition itself.
- Since this is only a partial chunk, definitions referenced here but not shown, such as stage transition helpers and later module rules, should be treated as unresolved rather than inferred.

### Chunk 2: `chunk-abeab600c886-00002-of-00010`

## `sources/binutils-gdb/Makefile.in` (chunk)

**Purpose**
This chunk is the recursive-build driver for a large set of host-side subdirectories: `cgen`, `dejagnu`, `etc`, `fastjar`, `fixincludes`, `flex`, `gas`, `gcc`, `gmp`, and `mpfr` (with `mpc` configuration beginning at the end). It wires top-level phony targets to per-module `configure`, `all`, `check`, install, documentation, and cleaning actions, and adds bootstrap-stage variants for modules that participate in staged compiler builds.

**Important symbols / configuration**
- `maybe-*` targets are conditional wrappers guarded by `@if <module>` / `@if <module>-bootstrap`; they expose module work only when that component is enabled.
- `configure-<module>` rules create `$(HOST_SUBDIR)/<module>`, derive `topdir` from `$(srcdir)`, and run that module’s `configure` with `$(HOST_CONFIGARGS)`, `build_alias`, `host_alias`, and `target_alias`.
- Recursive make consistently forwards tool variables through `$(BASE_FLAGS_TO_PASS)` plus explicit `AR/AS/CC/CXX/LD/NM/RANLIB/DLLTOOL/WINDRES/WINDMC`.
- Environment plumbing is centralized through `$(HOST_EXPORTS)`, `$(EXTRA_HOST_FLAGS)`, `$(POSTSTAGE1_HOST_EXPORTS)`, `$(STAGE*_FLAGS_TO_PASS)`, and `$(EXTRA_BOOTSTRAP_FLAGS)`.
- Stage-aware modules (`fixincludes`, `gas`, `gcc`, `gmp`, `mpfr`) define `configure-stage1...stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, each rebinding `CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, and `TFLAGS`.
- GCC-specific extras:
  - `configure-gcc` and staged GCC config append `@gcc_host_pie@`.
  - GCC recursive builds also pass `$(EXTRA_GCC_FLAGS)`.
- GMP/MPFR-specific extras:
  - Built with `--disable-shared`.
  - Build invocations force `AM_CFLAGS="-DNO_ASM"`.
  - GMP configuration additionally forces `LEX="touch lex.yy.c"` and uses synthetic `--host=none-... --target=none-...`.
- Auto-profile/auto-feedback stages inject profiling hooks:
  - `stageautoprofile` runs `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before `make`.
  - `stageautofeedback` passes `PERF_DATA=perf.data`.

**Dependencies and integration role**
- This file is a top-level orchestration layer, not the implementation of the tools themselves.
- Each module depends on its own generated `$(HOST_SUBDIR)/<module>/Makefile`; many rules short-circuit with `[ -f ./<module>/Makefile ] || exit 0`.
- Documentation/install/clean targets are normalized across modules, so higher-level targets can treat heterogeneous subprojects uniformly.
- Bootstrap stage rules integrate host tools and compiler pieces into the multi-stage GCC build pipeline by switching the active stage directory state (`stage1-start`, `stage2-start`, etc.) and stage-local flags.

**Module-specific behavior visible here**
- `fastjar` and `flex` only run `check` for native toolchains: `if [ '$(host)' = '$(target)' ]`.
- `fixincludes` explicitly does not support `TAGS` or `install-dvi`; those targets are empty.
- `gmp` and `mpfr` have empty `install-*` targets here, so this top-level layer does not install them.
- `cgen`, `dejagnu`, `etc`, `fastjar`, `flex`, `gas`, and `gcc` all expose the standard doc targets: `info`, `dvi`, `pdf`, `html`, `TAGS`, plus install variants.

**Risks / maintenance concerns**
- The file is highly repetitive; any behavioral fix must be replicated across many near-identical target families.
- Correctness depends heavily on shared variables such as `$(HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, and per-stage flag sets; silent misconfiguration could fan out across many modules.
- The `eval ... sed ... export` pattern for `$(EXTRA_HOST_FLAGS)` is shell-fragile and sensitive to quoting.
- Stage-specific rules duplicate logic for `fixincludes`, `gas`, `gcc`, `gmp`, and `mpfr`; divergence between modules or stages is easy to introduce.
- Empty/no-op install targets for bundled libraries (`gmp`, `mpfr`) are important: consumers must not assume all enabled modules are installable from this layer.

**Study notes**
- Read this as generated orchestration code: the interesting behavior is in how variables are threaded, not in algorithmic logic.
- The main structural split is:
  1. `configure-<module>`
  2. `all/check/install/doc/clean`
  3. optional staged bootstrap variants
- For compiler bootstrap understanding, focus on `fixincludes`, `gas`, and `gcc`; they show the full staged pattern.
- For bundled math libraries, note the deliberate non-ASM, non-shared configuration and no-op install targets.

### Chunk 3: `chunk-abeab600c886-00003-of-00010`

## `sources/binutils-gdb/Makefile.in` (chunk `chunk-abeab600c886-00003-of-00010`)

**Purpose**
This chunk is the generated top-level recursive-build logic for a set of host-side subprojects: `mpc`, `isl`, `gold`, `gprof`, `gprofng`, `gettext`, `tcl`, `itcl`, `ld`, and the start of `libbacktrace`. It wires configure/build/check/install/doc/clean targets, plus many GCC bootstrap-stage variants, into the binutils-gdb superbuild.

**Important symbols and configuration**
- `maybe-configure-*`, `configure-*`, `all-*`, `check-*`, `install-*`, `clean-*`: wrapper targets gated by `@if <module>` or `@if <module>-bootstrap`.
- `@if gcc-bootstrap` and `stage_current`: some non-stage targets are forced to align with the active bootstrap stage.
- `HOST_SUBDIR`, `srcdir`, `PWD_COMMAND`, `mkinstalldirs`: establish per-module build directories and compute relative `--srcdir`.
- `HOST_CONFIGARGS`, `build_alias`, `host_alias`, `target_alias`: common triplet/configure propagation into each submodule.
- `HOST_EXPORTS`, `POSTSTAGE1_HOST_EXPORTS`, `EXTRA_HOST_FLAGS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`: environment and recursive make flag plumbing.
- Stage-specific knobs:
  - `STAGE1/2/3/4_*`
  - `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`
  - `STAGEautoprofile_*`, `STAGEautofeedback_*`
  - `--with-build-libsubdir=$(HOST_SUBDIR)` appears after stage1 so later stages can reuse stage-specific build locations.
- Auto-FDO hooks:
  - `stageautoprofile` runs `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before `make`.
  - `stageautofeedback` passes `PERF_DATA=perf.data`.

**Per-module behavior visible here**
- `mpc`: configured `--disable-shared`, `--disable-maintainer-mode`, with injected GMP/MPFR flags via `@extra_mpc_gmp_configure_flags@` and `@extra_mpc_mpfr_configure_flags@`.
- `isl`: similar to `mpc`, with `@extra_isl_gmp_configure_flags@`; many recursive makes add `V=1`.
- `gold`, `ld`, `libbacktrace`: straightforward recursive configure/build/install flows with full stage variants.
- `gprof`, `gprofng`, `tcl`, `itcl`: non-staged host tools/extensions in this chunk; many targets prepend `@: $(MAKE); $(unstage)`, suggesting they should run outside bootstrap staging context.
- `gettext`: configured from `gettext/gettext-runtime`, heavily pruned with `--disable-shared --disable-threads --disable-java --disable-csharp --with-pic --disable-libasprintf`; several doc targets are explicit no-ops because gettext does not support them.
- `tcl`: `mostlyclean-tcl` is also an explicit no-op.

**Dependencies and integration role**
- These rules integrate third-party math libs (`mpc`, `isl`), linkers (`gold`, `ld`), profiling tools (`gprof`, `gprofng`), runtime/i18n pieces (`gettext`), scripting deps (`tcl`, `itcl`), and support libs (`libbacktrace`) into one coordinated host build.
- The stage-specific targets tie these subprojects into GCC bootstrap pipelines, so host libraries/tools can be rebuilt with stage-local compilers and flags.

**Risks**
- Heavy copy-paste/generator output means changes are easy to miss across modules or stages.
- Correctness depends on many external substitutions/macros not shown here; a bad expansion in `HOST_EXPORTS`, `HOST_CONFIGARGS`, or stage flag variables can break many modules at once.
- Module-specific exceptions are subtle:
  - gettext doc/install-doc targets are intentionally empty.
  - tcl lacks `mostlyclean`.
  - `isl` adds `V=1` in places where similar modules do not.
- `test ! -f $(HOST_SUBDIR)/<mod>/Makefile || exit 0` skips reconfiguration if a Makefile exists, which can preserve stale configuration unexpectedly.
- Relative `topdir` computation via `sed` is repeated everywhere; path bugs would affect all recursive configure invocations.

**Study notes**
- Treat this file as generated orchestration, not hand-maintained business logic.
- The real pattern is: conditionally configure subdir, propagate triplets/flags, then recurse into per-module `make`.
- For understanding bootstrap behavior, compare the same module across `configure-stage1-*`, `configure-stage2-*`, and `all-stage*` rules.
- For module-specific build quirks, the most informative lines are the extra configure flags and any no-op targets.

### Chunk 4: `chunk-abeab600c886-00004-of-00010`

## `sources/binutils-gdb/Makefile.in`

Partial-view notes for this chunk only.

- **Purpose:** This section is the top-level recursive-build orchestration for several host-side subprojects in the binutils-gdb tree: `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`, `libgui`, `libiberty`, `libiberty-linker-plugin`, and the beginning of `libiconv`. It wires each module into configure/build/clean/check/install/doc targets, with special handling for GCC bootstrap stages and profile-guided build variants.

- **Important symbols / configuration:**
  - Stage control: `$(current_stage)`, `stage1-start`, `stage2-start`, `stage3-start`, `stage4-start`, `stageprofile-start`, `stagetrain-start`, `stagefeedback-start`, `stageautoprofile-start`, `stageautofeedback-start`.
  - Per-stage flags: `STAGE{1,2,3,4,profile,train,feedback,autoprofile,autofeedback}_{CFLAGS,CXXFLAGS,GENERATOR_CFLAGS,TFLAGS,CONFIGURE_FLAGS}`.
  - Recursive make plumbing: `$(HOST_SUBDIR)`, `$(HOST_EXPORTS)`, `$(POSTSTAGE1_HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(POSTSTAGE1_FLAGS_TO_PASS)`, `$(STAGE1_FLAGS_TO_PASS)`, `$(EXTRA_BOOTSTRAP_FLAGS)`.
  - Configure inputs: `$(HOST_CONFIGARGS)`, `${build_alias}`, `${host_alias}`, `${target_alias}`, `--with-build-libsubdir=$(HOST_SUBDIR)`.
  - Tool exports passed to doc/clean/install-like targets: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`.
  - Special placeholders/macros:
    - `@extra_host_libiberty_configure_flags@`
    - `@extra_linker_plugin_flags@`, `@extra_linker_plugin_configure_flags@`
    - `@host_libs_picflag@`
    - `$(AUTO_PROFILE)`, `PERF_DATA=perf.data`

- **Dependencies visible in the chunk:**
  - Every module depends on its own `configure` script under `$$s/$$module_srcdir/configure`.
  - Directory creation is delegated to `$(srcdir)/mkinstalldirs`.
  - Relative source-path resolution uses shell + `sed`.
  - Build/test/install/doc actions are delegated to the module-local `Makefile` under `$(HOST_SUBDIR)/<module>`.
  - `libiberty-linker-plugin` is a distinct build directory but reuses `module_srcdir=libiberty` with extra linker-plugin flags.
  - Auto-profile stages run an extra command `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before `make`.

- **Integration role:**
  - `maybe-*` targets gate work behind configure-time conditionals like `@if libcpp` or `@if libcpp-bootstrap`.
  - `configure-*` targets create out-of-tree build directories and run the module’s configure script with host/build/target triplets.
  - `all-*` and `all-stage*` targets feed stage-specific compiler flags into recursive sub-builds.
  - `clean-*`, `mostlyclean-*`, `distclean-*`, and `maintainer-clean-*` propagate cleanup into each module.
  - `check-*`, `install-*`, `install-strip-*`, and doc targets (`info`, `dvi`, `pdf`, `html`, `TAGS`, `install-*`) integrate each module into the top-level lifecycle.
  - The code shows deliberate per-module exceptions:
    - `libcody` has empty `install`, `install-strip`, and doc targets, with comments that it does not support them.
    - `libdecnumber` explicitly lacks `TAGS`.
    - `libgui` frequently prepends `$(unstage)`, unlike most other visible modules.

- **Notable per-module behavior in this chunk:**
  - `libbacktrace`, `libcpp`, `libdecnumber`, and `libiberty` follow the full bootstrap/staged template closely.
  - `libcody` supports staged configure/build/check/clean but intentionally omits several install/doc actions.
  - `libiberty-linker-plugin` is effectively a variant build of `libiberty` with installation of the normal library disabled and extra plugin-specific flags injected everywhere.
  - `libiconv` is configured with `--disable-shared @host_libs_picflag@`; the chunk cuts off mid-definition, so its later targets are not visible here.

- **Risks / maintenance concerns:**
  - Heavy copy-paste structure across modules and stages makes drift likely; a single fix may need to be replicated many times.
  - Silent no-op guards like `[ -f .../Makefile ] || exit 0` can mask missing configure/build steps.
  - `eval` over `$(EXTRA_HOST_FLAGS)` is shell-fragile and can mis-handle unusual quoting in flag values.
  - Stage-specific variable naming is case-sensitive and inconsistent-looking (`STAGEprofile_*`, `STAGEtrain_*`), which increases typo risk.
  - Auto-profile and autofeedback flows add hidden external dependencies (`$(AUTO_PROFILE)`, `perf.data`) that are not validated here.
  - Module capability differences are encoded manually, so top-level behavior may diverge subtly by library.

- **Study notes:**
  - Treat this as a generated recursive-make matrix: `configure -> all -> clean/check/install/docs`, multiplied by module and bootstrap stage.
  - When tracing one library, compare its ordinary targets with its `stage*` variants first; the semantic differences are mostly injected through exported flags and `POSTSTAGE1_*` variables.
  - For linker-plugin behavior, read `libiberty-linker-plugin` as “libiberty source, alternate configure/build personality.”
  - This chunk ends partway through `configure-stageautofeedback-libiconv`, so conclusions about `libiconv` must stay provisional.

### Chunk 5: `chunk-abeab600c886-00005-of-00010`

## `sources/binutils-gdb/Makefile.in`

Partial-view notes for the chunk covering host-side recursive build rules.

- **Purpose**
  - This section is a generated top-level orchestration layer for configuring, building, testing, documenting, installing, and cleaning many host subdirectories under `binutils-gdb`.
  - Visible modules include `libiconv`, `m4`, `readline`, `sid`, `sim`, `texinfo`, `zlib`, `gnulib`, `gdbsupport`, `gdbserver`, `gdb`, `expect`, `guile`, `tk`, `libtermcap`, `utils`, and `c++tools`.

- **Important symbols / configuration**
  - Feature gates use Automake-style conditionals such as `@if libiconv`, `@if zlib-bootstrap`, `@if gcc-bootstrap`; these decide whether targets exist at all.
  - Common recursive-build variables:
    - `HOST_SUBDIR`, `srcdir`, `HOST_CONFIGARGS`, `build_alias`, `host_alias`, `target_alias`
    - `HOST_EXPORTS`, `EXTRA_HOST_FLAGS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`
    - tool variables forwarded into sub-makes: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`
  - Path resolution is standardized:
    - `topdir` is computed differently for absolute vs relative `$(srcdir)`, including Windows drive-letter handling.
    - `module_srcdir=<module>` then drives `$$s/$$module_srcdir/configure`.
  - Bootstrap/stage-specific rules are especially dense for `libiconv` and `zlib`:
    - `configure-stage{1,2,3,4,...}-<module>`
    - `all-stage{1,2,3,4,...}-<module>`
    - `clean-stage{1,2,3,4,...}-<module>`
    - Stage knobs include `STAGE1_CFLAGS`, `STAGE2_CXXFLAGS`, `POSTSTAGE1_HOST_EXPORTS`, `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, `STAGEautofeedback_*`.
  - Special visible config hooks:
    - `libiconv` bootstrap config passes `--disable-shared` and `@host_libs_picflag@`.
    - `zlib` config passes `@extra_host_zlib_configure_flags@ @host_libs_picflag@`.
    - `stageautoprofile` runs `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the sub-make.
    - `stageautofeedback` passes `PERF_DATA=perf.data`.

- **Dependencies**
  - External tooling assumed here: `$(SHELL)`, `sed`, `mkinstalldirs`, per-module `configure` scripts, and recursive `$(MAKE)`.
  - Sub-makes depend on exported host/build environment rather than direct file inclusion.
  - Documentation and tag targets rely on each module’s own support; unsupported operations are stubbed out in this file.

- **Integration role**
  - This Makefile chunk is the super-build glue between the top-level build and each host component’s independent configure/make flow.
  - It normalizes staging, environment export, tool forwarding, and target naming so higher-level targets like `all-stage2`, `clean-stageprofile`, or `check-*` fan out consistently.
  - The repeated pattern shows that this file is not module logic; it is dispatch logic that keeps the multi-package toolchain build coherent.

- **Risks**
  - Heavy boilerplate means behavior drift is easy: a small difference between modules or stages can be hard to spot.
  - `eval` on `EXTRA_HOST_FLAGS` in doc/clean-style targets is fragile and could mis-handle unusual flag contents.
  - Many targets are silent no-ops or intentionally unsupported, e.g. empty `install-*`/`check-*` bodies for some modules, or comments like “doesn’t support pdf”; automation must not assume every target performs work.
  - Stage cleanup rules switch directories based on `$(current_stage)` and `stage*-start`; incorrect stage state could clean the wrong tree or skip cleanup.
  - This chunk begins mid-line and is partial, so any global variable definitions or target prerequisites outside the chunk are not visible here.

- **Study notes**
  - Read one module family end-to-end (`configure-*`, `all-*`, `check-*`, docs, clean) to learn the template; the rest mostly repeat it.
  - `@if ... @endif` blocks are configure-time substitutions, not shell conditionals.
  - The most ABI/build-sensitive logic in this chunk is the bootstrap staging for `libiconv` and `zlib`, especially `CFLAGS`/`CXXFLAGS`/`LIBCFLAGS` propagation and profile-guided stages.
  - For build debugging, focus on the exact recursive `$(MAKE)` invocation and exported variables rather than the surrounding repetition.

### Chunk 6: `chunk-abeab600c886-00006-of-00010`

## `sources/binutils-gdb/Makefile.in`

This chunk is the top-level recursive build orchestration for a large set of subprojects. It wires host-side modules (`c++tools`, `gnattools`, `lto-plugin`, `libcc1`, `gotools`, `libctf`, `libsframe`, `libgrust`) and one target-side module (`libstdc++-v3`) into the global `configure`/`all`/`check`/`install`/docs/clean lifecycle. The file is largely generated-pattern Make logic: each module gets `maybe-*` guards plus concrete targets that descend into `$(HOST_SUBDIR)/<module>` or `$(TARGET_SUBDIR)/libstdc++-v3` and re-run `$(MAKE)` with propagated toolchain and stage flags.

Important symbols and configuration visible here:
- Module enable guards: `@if <module>` and `@if <module>-bootstrap` decide whether targets exist at all.
- Directory roots: `$(HOST_SUBDIR)` for host tools/libraries, `$(TARGET_SUBDIR)` for target runtime/library pieces.
- Recursive build plumbing: `$(HOST_EXPORTS)`, `$(RAW_CXX_TARGET_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(TARGET_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(EXTRA_TARGET_FLAGS)`.
- Triples/configure args: `$(HOST_CONFIGARGS)`, `$(TARGET_CONFIGARGS)`, `build_alias`, `host_alias`, `target_alias`.
- Stage/bootstrap controls: `stage_current`, `stage1-start` ... `stage4-start`, `stageprofile-start`, `stagetrain-start`, `stagefeedback-start`, `stageautoprofile-start`, `stageautofeedback-start`.
- Per-stage flags: `STAGE{1,2,3,4}_CFLAGS`, `CXXFLAGS`, `GENERATOR_CFLAGS`, `TFLAGS`, plus `POSTSTAGE1_HOST_EXPORTS` / `POSTSTAGE1_FLAGS_TO_PASS`.
- Special module flags:
  - `lto-plugin` adds `--enable-shared` and `@extra_linker_plugin_flags@ @extra_linker_plugin_configure_flags@`.
  - `libcc1` also configures with `--enable-shared`.
  - `stageautofeedback-*` builds pass `PERF_DATA=perf.data`.
  - `stageautoprofile-*` invokes `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before make.
- Shared clean/doc recipes export tool vars by iterating `for flag in ...; do eval ...; done`, then recurse with explicit `AR/AS/CC/CXX/LD/NM/RANLIB/DLLTOOL/WINDRES/WINDMC`.

Integration role:
- This is the coordinating layer between top-level GCC/binutils build stages and submodule-local `configure`/`Makefile`s.
- Host modules are built with host-oriented exports and sometimes bootstrap-stage variants; target `libstdc++-v3` is built with target exports and explicit `RAW_CXX_FOR_TARGET`.
- `configure-target-libstdc++-v3` includes multilib invalidation logic: it records `$(CC_FOR_TARGET) --print-multi-lib`, compares against `multilib.out`, and deletes the subdir `Makefile` if multilib layout changed, forcing reconfigure.
- `libstdc++-v3` configure also sets `CONFIG_SITE=no-such-file`, which intentionally blocks ambient site defaults from influencing target runtime configuration.

Dependencies visible in the chunk:
- Shell helpers/scripts: `$(SHELL)`, `$(srcdir)/mkinstalldirs`, `sed`, `cmp`, `mv`, `rm`.
- Submodule-local `configure` scripts under `$$s/$$module_srcdir/configure`.
- A valid cross/native toolchain in exported vars, especially `CC_FOR_TARGET`, `RAW_CXX_FOR_TARGET`, linker plugin flags, and multistage compiler flags.
- Existing stage machinery elsewhere in the top-level Makefile (`stage*-start`, `$(unstage)`, `stage_current`), referenced but not defined in this chunk.

Risks and edge cases:
- The file is highly repetitive; any generated-template drift can create subtle inconsistencies across modules or stages.
- The `eval`-based export loop for `$(EXTRA_HOST_FLAGS)` / `$(EXTRA_TARGET_FLAGS)` is shell-quoting sensitive; malformed values can break recursion or export wrong data.
- Reconfigure decisions depend on presence/absence of subdir `Makefile`; stale files can mask config changes except where explicit invalidation exists (`libstdc++-v3` multilib logic).
- Bootstrap-stage rules switch directories conditionally (`stageN-start`), so stage bookkeeping errors can send builds/cleans to the wrong tree.
- `lto-plugin`, `libctf`, `libsframe`, `libgrust`, and `libstdc++-v3` have many stage-specific entry points; failures are likely to be integration/configuration issues rather than local compilation logic.

Study notes:
- Read this as a macro-expanded dispatcher, not hand-written logic per module.
- The meaningful variations are: host vs target export set, shared-library configure flags, linker-plugin extras, and multistage bootstrap handling.
- `libstdc++-v3` is the most behaviorally distinct section in this chunk because of multilib cache invalidation and explicit target C++ compiler propagation.
- If debugging build behavior, start by tracing which `maybe-*` guard is active, then inspect the exact recursive `$(MAKE)` line and the exported stage/toolchain variables for that module.

### Chunk 7: `chunk-abeab600c886-00007-of-00010`

## `sources/binutils-gdb/Makefile.in` (partial chunk)

**Purpose**
This chunk is top-level recursive-build orchestration for target runtime libraries in a GCC/binutils tree. It dispatches `configure`, staged bootstrap builds, docs, install, test, and cleanup for `libsanitizer`, `libvtv`, `libssp`, `newlib`, `libgcc`, `libbacktrace`, `libquadmath`, plus the tail of `libstdc++-v3` and start of `libgfortran`.

**Important symbols and configuration**
- Gate variables decide whether rules exist or run: `target-libsanitizer`, `target-libvtv`, `target-libssp`, `target-newlib`, `target-libgcc`, `target-libbacktrace`, `target-libquadmath`, plus `*-bootstrap` variants and `gcc-bootstrap`.
- Recursive rule families follow a template:
  - `maybe-configure-*`, `configure-*`
  - `all-*`, `check-*`, `install-*`, `install-strip-*`
  - doc/install-doc targets: `info`, `dvi`, `pdf`, `html`, `TAGS`, `install-info`, etc.
  - cleanup targets: `mostlyclean`, `clean`, `distclean`, `maintainer-clean`
- Bootstrap stage rules are duplicated per stage: `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`.
- Core variables passed into submakes/configures:
  - paths/context: `TARGET_SUBDIR`, `srcdir`, `PWD_COMMAND`, `HOST_SUBDIR`
  - triplets/args: `TARGET_CONFIGARGS`, `build_alias`, `host_alias`, `target_alias`
  - tool exports: `RAW_CXX_TARGET_EXPORTS` for C++-sensitive libs, `NORMAL_TARGET_EXPORTS` for others
  - tool/flag propagation: `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`
  - bootstrap knobs: `STAGE*_CONFIGURE_FLAGS`, `STAGE*_TFLAGS`, `current_stage`
  - profiling helpers: `AUTO_PROFILE`, `cpu_type`, `PERF_DATA=perf.data`
- Multilib invalidation logic is central: `$(CC_FOR_TARGET) --print-multi-lib` writes `multilib.tmp`; if it differs from `multilib.out`, the subdir `Makefile` is deleted so the module gets reconfigured.

**Dependencies**
- External shell tools: `cmp`, `sed`, `mv`, `rm`, test operators, subshell `cd`.
- Helper script: `$(srcdir)/mkinstalldirs`.
- Per-library configure scripts under module source dirs, e.g. `libsanitizer/configure`, `libgcc/configure`.
- Recursive `$(MAKE)` in `$(TARGET_SUBDIR)/<module>`.
- `RAW_CXX_FOR_TARGET` is explicitly injected for C++-using targets like `libsanitizer` and `libvtv`.

**Integration role**
- This Makefile fragment is the umbrella coordinator between the top-level build and each target runtime library’s own configure/build system.
- It separates modules requiring C++ bootstrap handling (`libsanitizer`, `libvtv`) from more standard target libs (`libssp`, `newlib`, `libgcc`, `libbacktrace`, `libquadmath`) via different export sets.
- Stage-specific targets integrate these runtime libraries into multi-stage GCC bootstrap and profile-guided build flows.

**Notable per-library differences visible here**
- `libsanitizer` and `libvtv` use `RAW_CXX_TARGET_EXPORTS` and force `'CXX=$$(RAW_CXX_FOR_TARGET)'`.
- `libssp`, `newlib`, `libgcc`, `libbacktrace`, `libquadmath` use `NORMAL_TARGET_EXPORTS`.
- `libgcc` has explicit capability exceptions:
  - `check-target-libgcc` is a dummy “uncheckable module”.
  - `TAGS-target-libgcc` and `install-dvi-target-libgcc` are empty/no-op.
- `stageautoprofile` runs an extra helper before `make`:
  - `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)`
- `stageautofeedback` passes `PERF_DATA=perf.data`.

**Risks**
- Heavy copy-generated repetition makes drift or inconsistent fixes likely across libraries/stages.
- `eval` over `$(EXTRA_TARGET_FLAGS)` is shell-sensitive and can misbehave with unusual quoting/content.
- Reconfiguration depends only on multilib output changes; other config-sensitive environment changes may leave stale subdir `Makefile`s.
- Stage rules mutate build context via `stage*-start`; incorrect `current_stage` state could cause confusing rebuild/clean behavior.
- Mixed use of `RAW_CXX_TARGET_EXPORTS` vs `NORMAL_TARGET_EXPORTS` is easy to break if a library’s language/tool needs change.

**Study notes**
- Treat this as autogenerated template logic, not hand-written per-module policy.
- The chunk starts mid-`libstdc++-v3` cleanup/installcheck block and ends mid-`configure-target-libgfortran`; full behavior for those modules is not visible here.
- If studying one library, compare:
  - configure-time export set
  - whether staged bootstrap rules exist
  - whether doc/test targets are real or stubbed
  - any extra profiling/bootstrap hooks beyond the common template.

### Chunk 8: `chunk-abeab600c886-00008-of-00010`

## `sources/binutils-gdb/Makefile.in`

This chunk is a generated top-level orchestration block for many `target-*` runtime/support subprojects. It wires the super-build to configure, build, test, install, document, and clean per-target libraries under `$(TARGET_SUBDIR)`, rather than implementing library logic itself.

**Purpose**
- Drives recursive builds for visible target modules: `libgfortran`, `libobjc`, `libgo`, `libphobos`, `libtermcap`, `winsup`, `libgloss`, `libffi`, `zlib`, `rda`, `libada`, `libgm2`, and the start of `libgomp`.
- Normalizes a repeated lifecycle: `configure`, `all`, `check`, `install`, `install-strip`, doc targets (`info/dvi/pdf/html/TAGS`), `install-*` doc targets, and cleanup (`mostlyclean/clean/distclean/maintainer-clean`).
- Adds bootstrap-aware variants for some runtimes, especially `libphobos` and `zlib`, with stage-specific configure/build/clean rules.

**Important symbols/configuration**
- `$(TARGET_SUBDIR)`: per-target build root; each library builds in its own subdir.
- `$(NORMAL_TARGET_EXPORTS)`: exports target toolchain/env into recursive configure/make calls.
- `$(TARGET_CONFIGARGS)`, `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_TARGET_FLAGS)`, `$(TARGET_FLAGS_TO_PASS)`: main argument plumbing into sub-configures and sub-makes.
- `build_alias`, `host_alias`, `target_alias`: explicit triplets passed to sub-configures.
- `CONFIG_SITE=no-such-file`: deliberately disables ambient site config leakage during configure.
- `$(CC_FOR_TARGET) --print-multi-lib`: multilib probe; output is cached in `multilib.out`, and a changed result invalidates the subdir `Makefile`.
- `topdir` computation via `case $(srcdir)` + `sed`: supports absolute and relative source trees, including Windows drive-prefix paths.
- Tool vars propagated into doc/maintenance invocations: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`.

**Dependencies and integration role**
- Depends on helper scripts/macros outside the chunk: `mkinstalldirs`, stage-switch targets like `stage1-start`, and export/flag macros.
- Each module must provide its own `configure` script and subdir `Makefile` targets; this file is only the dispatcher.
- Integration is recursive: top-level rules `cd` into `$(TARGET_SUBDIR)/<module>` and re-invoke `$(MAKE)` with target-specific flags.
- Bootstrap integration is stronger for `libphobos` and `zlib`, which get dedicated stage1/2/3/4 and profile/train/feedback/autoprofile/autofeedback flows.

**Visible module-specific behavior**
- `libgfortran`, `libobjc`, `libgo`, `winsup`, `rda`, `libada`, `libgm2`: mostly standard pattern.
- `libobjc`: explicitly lacks `TAGS` and `install-dvi`.
- `libtermcap`: `check` is a dummy; `mostlyclean/clean/distclean/maintainer-clean` are dummy unsupported targets.
- `libgloss`: `check` is a dummy uncheckable target.
- `libffi`: configured with `--disable-shared --with-pic`; `install` and `install-strip` are dummy/uninstallable.
- `libphobos`, `zlib`: extra bootstrap staging. Stage2+ configures add `--with-build-libsubdir=$(HOST_SUBDIR)`. Stage builds pass `CFLAGS/CXXFLAGS/LIBCFLAGS` and `TFLAGS`. `stageautoprofile` prepends `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)`, and `stageautofeedback` injects `PERF_DATA=perf.data`.
- `libgomp`: chunk only reaches the beginning of its stage1 configure rule.

**Risks**
- Heavy copy-paste generation means behavior drift is easy to miss; module exceptions are scattered and subtle.
- Multilib cache invalidation only notices `--print-multi-lib` changes; other configure-sensitive env changes may leave stale subdir `Makefile`s.
- Recursive `make` plus shell `eval` of `$(EXTRA_TARGET_FLAGS)` increases quoting fragility.
- Dummy targets can hide missing support behind successful no-op exits.
- Bootstrap stage rules are complex and error-prone, especially around current-stage switching and alternate build subdirs.

**Study notes**
- Treat this as generated build choreography, not hand-maintained business logic.
- The important pattern is: probe multilib -> maybe delete stale sub-`Makefile` -> compute `topdir` -> run sub-`configure` -> recurse with exported tools/flags.
- For understanding a specific runtime, pair these rules with that runtime’s own `configure`/`Makefile`; this file only explains when and how it is entered.
- The bootstrap-enabled libraries are the most ABI/toolchain-relevant part of this chunk because they vary flags and build subdir layout by stage.

### Chunk 9: `chunk-abeab600c886-00009-of-00010`

## `sources/binutils-gdb/Makefile.in`

This chunk is the top-level recursive-make glue for GCC target runtime libraries and bootstrap stage management. It configures, builds, checks, installs, documents, cleans, and stage-switches target-side runtimes such as `libgomp`, `libitm`, `libatomic`, `libgrust`, and `libgcobol`, then defines the multi-stage bootstrap pipeline (`stage1`..`stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`) used to rebuild GCC and compare stage outputs.

Important symbols and configuration visible here:
- Directory/stage routing: `TARGET_SUBDIR`, `HOST_SUBDIR`, `stage_current`, `stage_last`, `prev-*`, `stage*-*`.
- Recursive export/flags: `NORMAL_TARGET_EXPORTS`, `HOST_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `GCC_FLAGS_TO_PASS`, `RECURSE_FLAGS_TO_PASS`.
- Target configure inputs: `TARGET_CONFIGARGS`, `build_alias`, `host_alias`, `target_alias`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`.
- Stage-specific tuning: `STAGE1_TFLAGS`..`STAGE4_TFLAGS`, `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, `STAGEautofeedback_*`.
- Multilib invalidation: `$(CC_FOR_TARGET) --print-multi-lib` writes `multilib.tmp/out`; if changed, the subtree `Makefile` is removed to force reconfigure.
- Profile/bootstrap extras: `AUTO_PROFILE`, `cpu_type`, `PERF_DATA=perf.data`, `LEAN`, `STAMP`, `objext`, `compare`, `compare3`, `do-compare`, `do-compare3`.

Dependencies and integration role:
- Each target runtime subtree is configured by invoking its own `configure` script under `$(TARGET_SUBDIR)/<lib>`, passing top-level aliases and target config args.
- `libgomp` and `libatomic` have explicit stage-aware bootstrap rules; `libitm`, `libgrust`, and `libgcobol` in this chunk show only the non-staged top-level pattern.
- Language test aliases wire runtime checks into compiler testing: `check-c++` depends on `check-target-libstdc++-v3`, `check-target-libitm-c++`, and `check-target-libgomp-c++`; `check-fortran` pulls in `libgomp` Fortran checks; `check-cobol` pulls in `libgcobol`.
- Bootstrap targets (`bootstrap`, `bootstrap4`, `profiledbootstrap`, `autoprofiledbootstrap`) rebuild host/target pieces stage-by-stage, then run final `all-host all-target`.
- Stage start/end rules physically rename build directories, making the active stage appear at canonical names like `gcc`, `bfd`, and `$(TARGET_SUBDIR)`.

Risks and maintenance notes:
- The file is heavily copy-pasted across libs and stages; drift or inconsistent fixes are likely.
- Stage switching relies on many `mv` operations across build directories; interrupted builds can leave the tree in a partially staged state.
- Reconfigure invalidation keys mostly off multilib output; other toolchain/config changes may not force a refresh unless the subtree `Makefile` is absent.
- `stagefeedback-start` copies/link-propagates profiling data (`*.da`) from `prev-*` trees, so PGO flow depends on filesystem layout and tool-generated profile files matching expectations.
- `compare`/`compare3` only compare `*.o` and honor `@compare_exclusions@`; bootstrap correctness here is ABI/object-output oriented rather than full artifact equivalence.
- `LEAN` mode deliberately deletes prior stages, which saves space but disables later comparisons and some recovery paths.
- Autoprofile/autofeedback stages inject extra behavior before recursive `make`, including a CPU-specific helper script and `PERF_DATA=perf.data`; these are important if studying automated profile-guided bootstrap behavior.

Study notes:
- The visible pattern for each runtime is: `configure-*` -> `all-*`/`check-*`/`install-*`/doc/clean wrappers -> optional stage-specific variants.
- The visible pattern for bootstrap is: `*-start` swaps directories in, `*-bubble` rebuilds that stage, `*-end` swaps them back, then `compare` targets validate stage reproducibility.
- If tracing a build failure, first identify whether it is in top-level staging logic, subtree configure invalidation, or the recursive `$(MAKE)` issued inside the target library directory.

### Chunk 10: `chunk-abeab600c886-00010-of-00010`

## `sources/binutils-gdb/Makefile.in` (chunk)

This chunk is the generated dependency matrix for the top-level `binutils-gdb` super-build. It does not implement tool logic; it encodes build ordering, optional-vs-required module relationships, bootstrap staging, install sequencing, and regeneration rules for the autogen/autoconf-based build system.

Important symbols and configuration:
- `configure-*`, `all-*`, `install-*`, `check-*`, `info-*`, `dvi-*`, `pdf-*`, `html-*` are the build graph nodes.
- `maybe-*` targets express soft/optional dependencies; plain targets express hard ordering. The comment explicitly documents this distinction.
- `@if gcc-bootstrap` / `@if gcc-no-bootstrap` switch the graph between staged GCC bootstrap mode and single-pass mode.
- Stage variants are pervasive: `stage1`..`stage4`, plus `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`. These duplicate configure/build edges per bootstrap phase.
- `stage_last` is used for modules that must wait until the final compiler stage in bootstrap mode.
- `CONFIGURE_GDB_TK`, `GDB_TK`, `INSTALL_GDB_TK` are substituted configure-time knobs controlling Tk-enabled GDB targets.
- Regeneration hooks:
  - `AUTOGEN = autogen` rebuilds `Makefile.in` from `Makefile.tpl` and `Makefile.def`.
  - `AUTOCONF = autoconf` rebuilds `configure` from `configure.ac` and macro files.
  - `config.status` and `Makefile` are regenerated conventionally.
- `.NOEXPORT` and `MAKEOVERRIDES=` prevent command-line variable leakage into submakes.

Dependencies and integration role:
- GCC is a central hub. Its configure/build rules depend on math libs (`gmp`, `mpfr`, `mpc`, `isl`), binutils pieces (`binutils`, `gas`, `ld`, `gold`, `lto-plugin`), support libs (`libiberty`, `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`), and tooling (`build-bison`, `build-flex`, `build-texinfo`, `build-libcpp`, `build-fixincludes`).
- Host-side binary utilities are layered explicitly:
  - `bfd` depends on `libiberty`, optionally `gettext`, `zlib`, `libsframe`.
  - `opcodes` depends on configured/built `bfd` and `libiberty`.
  - `binutils`, `gas`, `ld`, `gold`, `gprof`, `gprofng`, `libctf` each pull from `bfd`, `opcodes`, `libiberty`, parser generators, and localization pieces as needed.
- GDB/GDBserver/GDBsupport integrate with `gnulib`, `readline`, `sim`, `libiconv`, `bfd`, `opcodes`, `libctf`, `libbacktrace`, and optionally Tk.
- Target runtime libraries are sequenced around GCC and each other:
  - In bootstrap mode, many target libs only configure after the corresponding staged GCC build.
  - In no-bootstrap mode, most `configure-target-*` rules depend on `maybe-all-target-libgcc`.
  - `libphobos` additionally depends on target `libbacktrace`, `zlib`, and `libatomic`.
  - `libsanitizer`, `libvtv`, `libffi`, `libitm`, `libgcobol` have explicit ties to `libstdc++-v3`.
  - Many target libraries also wait on `newlib`/`libgloss`, reflecting bare-metal/newlib integration.
- Language/toolchain-specific edges are visible:
  - `libgo` needs target `libffi`, `libbacktrace`, `libatomic`, and in some cases `libstdc++-v3`.
  - `gnattools` needs target `libada`; `gotools` needs target `libgo`.
  - Tcl/Tk/Itcl/Expect/DejaGnu form their own dependency cluster.

Risks:
- This is generated file output; manual edits are likely to be overwritten by `autogen` or `autoconf`.
- The stage explosion makes dependency drift easy: adding a module often requires updating many stage-specific rules consistently.
- The mix of hard and soft edges is subtle; converting a `maybe-*` dependency to a hard dependency can unnecessarily constrain configurations, while weakening a hard dependency can produce late or non-obvious build failures.
- Serialization is partly delegated to `@serialization_dependencies@`; parallel-build behavior depends on configure-time expansion not visible in this chunk.
- Repeated dependency blocks for bootstrap/no-bootstrap and target/newlib cases make omissions hard to spot during maintenance.

Study notes:
- Read this as a declarative DAG, not as procedural make recipes.
- The most important patterns are:
  - staged GCC bootstrap fan-out,
  - host toolchain layering (`libiberty` -> `bfd` -> `opcodes` -> `binutils/gas/ld/gold/gdb`),
  - target runtime libraries hanging off `libgcc` and sometimes `libstdc++-v3`,
  - configure-time regeneration via `autogen`/`autoconf`.
- If tracing why a module builds late or only in some configurations, search for all `configure-<module>`, `all-<module>`, and `install-<module>` variants, including `stage*` forms and `gcc-bootstrap` conditionals.
