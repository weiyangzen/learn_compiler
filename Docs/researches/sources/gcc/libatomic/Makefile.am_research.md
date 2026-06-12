# Research: sources/gcc/libatomic/Makefile.am

## Purpose
`sources/gcc/libatomic/Makefile.am` is the hand-maintained Automake description for building and installing libatomic. It defines the library targets, conditional source selection, pattern-based object generation for per-size atomic operations, installation side effects into the GCC build tree, and integration with multilib and testsuite infrastructure.

## Important APIs/Data Structures
- Automake target variables define the build outputs: `toolexeclib_LTLIBRARIES = libatomic.la` and `noinst_LTLIBRARIES = libatomic_convenience.la`.
- Build-path and include model variables include `config_path`, `search_path`, `DEFAULT_INCLUDES`, `AM_CFLAGS`, `AM_CCASFLAGS`, and `AM_LDFLAGS`.
- Versioning and linker-control variables include `libatomic_version_script`, `libatomic_version_dep`, `libatomic_version_info`, `libatomic_darwin_rpath`, and `libatomic_la_LDFLAGS`.
- The per-size code-generation model is described by `SIZES`, `SIZEOBJS`, `PAT_SPLIT`, `PAT_BASE`, `PAT_N`, `PAT_S`, `M_SIZE`, `M_IFUNC`, `M_FILE`, `all_c_files`, `M_SRC`, and the `%_.lo` pattern rule.
- Installation/copy helper state includes `gcc_objdir`, `stmp-libatomic`, and optional `libatomic_asneeded.so` / `libatomic_asneeded.a` outputs.

## Control Flow
- The file declares `testsuite` as the only subdirectory and computes `gcc_version`, search paths, include flags, and default compiler/linker flag plumbing.
- Shared-library versioning is conditional. If `LIBAT_BUILD_VERSIONED_SHLIB` is true, GNU ld and Sun ld branches choose different version-script flags, and the Sun branch synthesizes `libatomic.map-sun` from `libatomic.map` plus built objects.
- Darwin-specific rpath flags are appended only when `ENABLE_DARWIN_AT_RPATH` is active.
- Source selection branches on `PARTIAL_VXWORKS`. The reduced VxWorks path builds only `fenv.c`, `fence.c`, and `flag.c`; the normal path adds the generic atomic operation implementations and enables generated size-specific objects.
- The normal path defines a synthetic-object pipeline. `SIZEOBJS` names operation families, `SIZES` determines supported operand widths, and the `%_.lo` rule decodes filenames like `load_8_.lo` or `cas_16_1_.lo` into preprocessor defines and source-file selection.
- `libatomic_la_LIBADD` is assembled from all `(operation,size)` combinations and may be extended with IFUNC alternates for selected architectures.
- Architecture-conditional IFUNC blocks add alternative implementations for AArch64, ARM, i386, x86_64, and LoongArch. AArch64 may also add `atomic_16.S` to the source list.
- `all-multi` is amended to depend on `$(libatomic_la_LIBADD)` so dependency fragments exist before Automake reloads makefiles in parallel builds.
- `all-local` triggers `stmp-libatomic`, which copies the built libtool archive into the sibling GCC build directory, optionally creates `as-needed` linker-script aliases, removes the copied `.la` file to avoid insecure RPATH propagation, and stamps completion.
- During installation, `install-asneeded` mirrors the alias creation logic into `$(DESTDIR)$(toolexeclibdir)` when `LIBAT_BUILD_ASNEEDED_SOLINK` is enabled.
- The file ends by including target-specific overrides from `$(tmake_file)` and GCC's shared multilib rules from `../multilib.am`.

## Dependencies
- Depends on Automake/Libtool conventions and on configure-substituted variables such as `SIZES`, `config_path`, `libtool_VERSION`, `lt_host_flags`, `toolexeclibdir`, and many conditionals.
- Requires source files for the generic atomic operation families and optional architecture-specific assembly sources.
- Assumes Perl is available when the Sun version-script path is used.
- Relies on GCC build-tree layout, especially the sibling `gcc/` object directory used by `stmp-libatomic`.

## Integration Points
- Produces both the installable libtool library and a convenience variant reused elsewhere in the GCC build.
- Copies build outputs into the GCC object tree so other GCC components can locate `libatomic` similarly to `libgcc`.
- Includes `$(tmake_file)` to allow target-specific fragments to override or extend the generic recipe set.
- Includes `../multilib.am`, making libatomic participate in GCC's multilib expansion.
- Exposes `testsuite` as a recursive subdir, tying library build outcomes to target validation infrastructure.

## Risks
- The filename-decoding `%_.lo` rule is compact but subtle; changes can silently break the mapping from generated object names to source files or IFUNC alternatives.
- The comment explicitly notes a non-obvious dependency-management limitation around VPATH and generated `.Ppo` fragments, so parallel-build regressions are a real risk area.
- The GCC object-directory copy step is intentionally nonstandard and includes an RPATH-related workaround; small edits there can reintroduce insecure link paths.
- Many behaviors are guarded by configure-time conditionals, so a build may exercise radically different code paths across targets and host toolchains.

## Test/Build Signals
- `SUBDIRS = testsuite` is the clearest signal that runtime validation exists and is expected to run recursively.
- `all-multi: $(libatomic_la_LIBADD)` is an explicit build-stability signal for parallel multilib builds.
- `stmp-libatomic` and `install-asneeded` show that successful builds should leave libatomic artifacts both in the install tree and in the GCC build tree.
- The `SIZES`-driven object list shows that configure determines which operand widths the library is expected to support on a given target.
