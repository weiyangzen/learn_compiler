# Chunk Research: chunk_d7ac1c501710_0004

Source path: `sources/newlib-cygwin/Makefile.in`
Line range: 23568-31130

## Scope

This chunk is a generated top-level `Makefile.in` slice for host-side subdirectories in the combined newlib/cygwin/GCC-style build tree. It starts mid-`libcpp` cleanup handling, then covers generated target families for `libdecnumber`, `libgui`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, `m4`, `readline`, `sid`, `sim`, `texinfo`, and the first part of `zlib`.

Most of the range follows one repeated template per module:

- `configure-<module>` and `maybe-configure-<module>`
- staged bootstrap configure targets for bootstrap-capable host libraries
- `all-<module>` and, where applicable, `all-stage*` plus matching `clean-stage*`
- `check`, `install`, and `install-strip`
- documentation and maintenance targets: `info`, `dvi`, `pdf`, `html`, `TAGS`, `install-info`, `install-pdf`, `install-html`, `installcheck`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean`

The chunk ends at `install-info-zlib`; the remaining `zlib` documentation/installcheck/clean targets continue after this line range.

## APIs And Targets Defined

- `maybe-*` phony targets expose conditional top-level entry points. Under Automake-style `@if <module>` conditionals, each `maybe-*` target depends on the real module target only when that module is enabled.
- `configure-*` targets create `$(HOST_SUBDIR)/<module>`, compute `topdir` from `$(srcdir)`, set `module_srcdir`, and invoke the module's `configure` script with `$(HOST_CONFIGARGS)`, `--build=${build_alias}`, `--host=${host_alias}`, and `--target=${target_alias}`.
- Bootstrap-enabled modules define staged configure/build/clean APIs for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`. In this chunk those are visible for `libdecnumber`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, and `zlib`.
- Normal build targets assign `TARGET-<module>=all` and call the module makefile with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, and `$(STAGE1_FLAGS_TO_PASS)`.
- `check-*` targets run subdirectory `check`; for bootstrap libraries such as `libdecnumber`, `libiberty`, and `libiconv`, they also pass `$(EXTRA_BOOTSTRAP_FLAGS)`.
- `install-*` and `install-strip-*` usually depend on `installdirs` and delegate `install`/`install-strip` to the subdirectory. `libiconv`, `texinfo`, and `zlib` have intentionally empty install/install-strip recipes in this chunk.
- Documentation and maintenance targets are exposed through the same generated forwarding pattern. They guard on a visible subdirectory `Makefile`, export host tools, convert `$(EXTRA_HOST_FLAGS)` into shell variables, and invoke the corresponding sub-make target.
- `libiconv` has empty no-op targets for unsupported `info`, `pdf`, `html`, `install-info`, `install-pdf`, and `install-html`.
- `libiberty-linker-plugin` is configured from `module_srcdir=libiberty` into the separate build directory `$(HOST_SUBDIR)/libiberty-linker-plugin`, with `--disable-install-libiberty`, `@extra_linker_plugin_flags@`, and `@extra_linker_plugin_configure_flags@`.
- `libiconv` configure targets append `--disable-shared`; `zlib` configure targets append `@extra_host_zlib_configure_flags@`; `libiberty` configure targets append `@extra_host_libiberty_configure_flags@`.

## Control Flow

The visible control flow is make dependency orchestration plus shell recipes:

1. Conditional `@if gcc-bootstrap` blocks make many configure/all targets depend on `stage_current`, ensuring the active bootstrap stage is selected before entering the module.
2. Conditional `@if <module>` or `@if <module>-bootstrap` blocks decide whether `maybe-*` targets expand into real dependencies.
3. Configure recipes short-circuit with `test ! -f $(HOST_SUBDIR)/<module>/Makefile || exit 0`, so repeated configure invocations are idempotent after the subdirectory makefile exists.
4. Staged configure and build recipes check `$(current_stage)` and call `$(MAKE) <stage>-start` when needed, then operate in the stage's mapped `$(HOST_SUBDIR)/<module>` directory.
5. Most sub-make invocations export `r` and `s` as build and source roots, then execute `cd $(HOST_SUBDIR)/<module> && $(MAKE) ...`.
6. Documentation and cleanup recipes guard on `[ -f ./<module>/Makefile ] || exit 0`, then run the requested sub-target with exported tool variables such as `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`.
7. Recipes generally terminate with `|| exit 1` around sub-make calls, making subdirectory failures propagate to the top-level make.

## State And Data Effects

- The recipes create host build directories under `$(HOST_SUBDIR)` using `$(SHELL) $(srcdir)/mkinstalldirs`.
- Configure recipes create subdirectory `Makefile`s and related configure outputs.
- Build and staged build targets update object files, libraries, tools, generated headers, and other module-local outputs inside each host subdirectory.
- Clean targets remove module-local build products; staged clean targets may first switch stage state by invoking `<stage>-start`.
- Install targets can write into installation prefixes through sub-make install rules, except for modules whose install targets are no-op in this chunk.
- The shell environment is significant state: `HOST_EXPORTS`, `POSTSTAGE1_HOST_EXPORTS`, `EXTRA_HOST_EXPORTS`, `EXTRA_HOST_FLAGS`, `STAGE*_CFLAGS`, `STAGE*_CXXFLAGS`, `LIBCFLAGS`, target flags, `TFLAGS`, and `PERF_DATA=perf.data` for `stageautofeedback` builds.
- `stageautoprofile` build recipes run `$$s/gcc/config/i386/$(AUTO_PROFILE)` before sub-make for bootstrap-capable modules, adding a profile-generation side effect outside normal compilation.

## Dependencies

- Top-level make variables and macros: `$(MAKE)`, `$(SHELL)`, `$(srcdir)`, `$(HOST_SUBDIR)`, `$(PWD_COMMAND)`, `$(HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(EXTRA_HOST_EXPORTS)`, `$(POSTSTAGE1_HOST_EXPORTS)`, `$(STAGE1_FLAGS_TO_PASS)`, `$(POSTSTAGE1_FLAGS_TO_PASS)`, and `$(EXTRA_BOOTSTRAP_FLAGS)`.
- Bootstrap/stage variables: `$(current_stage)`, `stage_current`, `<stage>-start`, `STAGE1_*`, `STAGE2_*`, `STAGE3_*`, `STAGE4_*`, `STAGEprofile_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, and `STAGEautofeedback_*`.
- Configure-time aliases and arguments: `$(HOST_CONFIGARGS)`, `${build_alias}`, `${host_alias}`, `${target_alias}`, `--with-build-libsubdir=$(HOST_SUBDIR)`, and module-specific configure substitutions such as `@extra_host_libiberty_configure_flags@`, `@extra_linker_plugin_flags@`, `@extra_linker_plugin_configure_flags@`, and `@extra_host_zlib_configure_flags@`.
- External scripts/tools: `$(srcdir)/mkinstalldirs`, each module's `configure` script, `sed`, shell `case`, `cd`, test expressions, and `gcc/config/i386/$(AUTO_PROFILE)`.
- Subdirectory makefiles for `libcpp`, `libdecnumber`, `libgui`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, `m4`, `readline`, `sid`, `sim`, `texinfo`, and `zlib`.

## Risks And Invariants

- This file is generated; manual edits risk being overwritten by regeneration and can desynchronize from `Makefile.tpl`/`Makefile.def`-style sources outside this chunk.
- The `maybe-*` conditional dependency pattern is an invariant. If a real target is attached outside its `@if` guard, disabled modules may become mandatory.
- Configure idempotence relies on the exact `Makefile` existence test. Changing the path or guard could rerun configure unexpectedly or skip required configuration.
- `libiberty-linker-plugin` intentionally builds `module_srcdir=libiberty` in a distinct output directory. Treating the module source directory as `libiberty-linker-plugin` would break configure.
- Stage recipes rely on `stageN-start` remapping state before entering `$(HOST_SUBDIR)/<module>`. Removing these calls can mix stage outputs.
- Post-stage builds intentionally use `POSTSTAGE1_HOST_EXPORTS` and `POSTSTAGE1_FLAGS_TO_PASS`, while stage 1 does not. Collapsing those paths would change bootstrap compiler selection.
- Some empty targets are intentional API stubs, especially for `libiconv`, `texinfo`, and `zlib` install/check/doc operations. A missing recipe is not automatically a bug.
- The repeated `eval`/`sed` export loop for `EXTRA_HOST_FLAGS` assumes flag strings are assignment-like. Values with unusual quoting, embedded shell metacharacters, or whitespace remain a fragile shell interface.
- The range starts and ends inside larger module blocks. Chunk-local analysis must not assume `libcpp` or `zlib` target families are complete here.

## Unresolved Cross-Chunk References

- The preceding chunk contains most of the `libcpp` target family; this chunk only includes `distclean-libcpp` and `maintainer-clean-libcpp`.
- The following chunk contains the rest of `zlib` targets after `install-info-zlib`, including later install documentation and cleanup targets.
- Definitions of `HOST_EXPORTS`, flag-passing macros, stage transition targets, `$(unstage)`, and `installdirs` are outside this chunk.
- The generator inputs that produced these repeated blocks are outside this chunk, so the authoritative module list and conditional symbols must be verified elsewhere.
- Module-local behavior for `configure`, `all`, `check`, `install`, documentation, and cleanup depends on each subdirectory's own `Makefile`, none of which is visible in this range.
