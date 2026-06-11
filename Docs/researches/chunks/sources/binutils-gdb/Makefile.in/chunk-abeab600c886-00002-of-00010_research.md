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
