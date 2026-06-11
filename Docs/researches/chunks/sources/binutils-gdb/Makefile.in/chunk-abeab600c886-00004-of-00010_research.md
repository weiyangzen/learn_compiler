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
