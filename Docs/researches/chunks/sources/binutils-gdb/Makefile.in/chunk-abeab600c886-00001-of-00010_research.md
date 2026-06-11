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
