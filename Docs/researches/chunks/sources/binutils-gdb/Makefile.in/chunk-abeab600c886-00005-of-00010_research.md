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
