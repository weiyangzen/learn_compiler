# Research: sources/gcc/Makefile.tpl

## Purpose
`sources/gcc/Makefile.tpl` is the AutoGen template for GCC's top-level recursive build `Makefile.in`. It defines the shared build vocabulary for host, target, and build-machine directories; emits the recursive `configure`, `all`, `check`, `install`, `clean`, and bootstrap stage rules; and centralizes how toolchain variables and environment state are propagated into sub-builds. This file is the policy layer for orchestrating the entire GCC tree rather than implementing one component's build directly.

## Important APIs/Data Structures
- AutoGen template directives such as `@if`, `@endif`, `[+ FOR ... +]`, and embedded Scheme helpers drive conditional rule generation and dependency expansion.
- Variable groups act as the main data structures:
  - `BASE_EXPORTS`, `BUILD_EXPORTS`, `HOST_EXPORTS`, `BASE_TARGET_EXPORTS`, `NORMAL_TARGET_EXPORTS`, and `RAW_CXX_TARGET_EXPORTS` encode environment payloads passed to recursive `configure` and `make` invocations.
  - `BASE_FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `EXTRA_TARGET_FLAGS`, `GCC_FLAGS_TO_PASS`, and related stage-specific variants encode recursive command-line state.
  - `SUBDIRS`, `TARGET_CONFIGDIRS`, `HOST_SUBDIR`, and `TARGET_SUBDIR` describe the recursive directory graph.
- Stage files `stage_current`, `stage_last`, and `stage_final` are persistent control-state markers for bootstrap progress.
- Embedded Scheme helpers such as `dep-target`, `make-dep`, `dep-kind`, and `make-postboot-dep` compute dependency edges between generated targets.

## Control Flow
The top-level flow starts by defining canonical Autoconf-substituted paths, tool variables, and export blocks. From there the template emits aggregated targets like `configure-host`, `configure-target`, `all-host`, `all-target`, and per-module `maybe-*` wrappers that guard work on whether a directory is enabled.

The `all` target is the primary orchestration entry point. In bootstrap configurations it first selects or creates the final stage marker, bubbles the chosen stage through rebuild/compare logic, unstages temporary symlinked directories, and then invokes recursive host and target builds with stage-aware flags. In non-bootstrap mode it directly recurses into `all-host` and `all-target`, with optional PGO training and rebuild phases when `--enable-pgo-build` was configured.

Per-module rules follow a common pattern: `maybe-configure-*`, `maybe-all-*`, `check-*`, `install-*`, and `install-strip-*` targets resolve dependencies, set up `r` and `s` path variables, export the appropriate toolchain environment, then run `$(MAKE)` inside the module's build directory. Target-library rules choose between `RAW_CXX_TARGET_EXPORTS` and `NORMAL_TARGET_EXPORTS` depending on whether an unconfigured or normal C++ environment is required.

Bootstrap support adds a second control-flow layer. `stageN-start` rotates stage directories into canonical names, `stageN-end` restores them, `stageN-bubble` rebuilds a stage and optionally compares object files, and `distclean-stageN` removes staged artifacts. The comparison logic walks `stageN-*` object trees, filters exclusions, and fails the bootstrap if unapproved object-file differences remain.

## Dependencies
- Generated from `Makefile.def` plus this template by `autogen`; the file itself declares `$(srcdir)/Makefile.in: ... $(srcdir)/Makefile.tpl $(srcdir)/Makefile.def`.
- Regeneration depends on Autoconf inputs such as `configure.ac`, `config/acx.m4`, `config/override.m4`, `config/proginstall.m4`, `config/elf.m4`, `config/isl.m4`, `config/gcc-plugin.m4`, and libtool `.m4` fragments.
- Runtime build dependencies are expressed as recursive relationships across host modules, target modules, and build modules, with special edges for GCC, `target-libgcc`, `target-libstdc++-v3`, `target-libatomic`, `newlib`, and `libgloss`.
- Shell utilities like `sed`, `find`, `mkdir`, `mv`, and the configured `$(SHELL)` are part of the operational dependency surface because many rules are shell-scripted.

## Integration Points
- Feeds the top-level generated `Makefile.in`, which then feeds the configured top-level `Makefile`.
- Integrates with GCC bootstrap by managing stage directories and by exporting stage-aware compiler wrappers such as `prev-gcc/xgcc` and `prev-gcc/xg++`.
- Integrates with subprojects by constructing their recursive environment, including compiler, linker, archive, sysroot, and rpath variables.
- Integrates with DejaGNU-style testing through generated `check-*` targets and `gcc-site.exp`.
- Integrates with installation logic through `install-*`, `install-strip-*`, `install-no-fixedincludes`, and GDB-specific install hooks.

## Risks
- The template is highly stateful: subtle changes to exported variables or stage-file semantics can break bootstrap in ways that only appear in later stages or in cross builds.
- Recursive shell quoting is fragile. Many values are re-quoted through `sed`, shell `eval`, and nested `make`; mistakes can mis-handle spaces, empty values, or tool wrappers.
- The dependency model mixes hard and soft dependencies. Incorrect classification can cause hidden underbuilds, build races, or unnecessary serialization.
- Bootstrap comparison relies on filesystem layout conventions and object-file stability. Platform-specific differences or path rewrites can produce spurious failures.
- Because this is a generator template, mistakes may fan out into many generated rules rather than one localized target.

## Test/Build Signals
- Successful regeneration signals are the ability to rebuild `Makefile.in`, `configure`, `config.status`, and the configured `Makefile` from this template and its inputs.
- Build health is exposed through aggregate targets like `all`, `configure-host`, `configure-target`, `all-host`, `all-target`, and `do-*` recursive wrappers.
- Bootstrap correctness signals include creation and cleanup of `stage_current`, `stage_last`, `stage_final`, successful `stageN-bubble` runs, and clean compare targets with no `.bad_compare`.
- Test signals are exposed through generated `check-*` rules, language-specific `check-gcc-*` targets, and library-specialized checks such as `check-target-libgomp-c++` and `check-target-libitm-c++`.
