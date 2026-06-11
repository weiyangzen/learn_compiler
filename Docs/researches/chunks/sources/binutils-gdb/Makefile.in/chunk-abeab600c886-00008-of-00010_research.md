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
