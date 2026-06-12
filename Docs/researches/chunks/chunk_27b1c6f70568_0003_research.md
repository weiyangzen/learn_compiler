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
