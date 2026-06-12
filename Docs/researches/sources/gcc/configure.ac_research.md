# Research: sources/gcc/configure.ac

## Purpose
Top-level Autoconf input for the GCC superproject. It defines how the umbrella tree detects build/host/target platforms, selects which subdirectories participate in a build, wires feature toggles such as bootstrap, gold, offload targets, and bundled-vs-system libraries, and emits substitutions consumed by generated `configure` scripts and makefiles across the tree.

## Important APIs/data structures
- Autoconf macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CANONICAL_TARGET`, `AC_PROG_INSTALL`, `AC_PROG_CC_C99`, `AC_PROG_CXX`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_SUBST`.
- Imported macro files via `m4_include(...)` from `config/*.m4` and libtool m4 files.
- Directory classification variables described in comments and populated through the file: `build_configdirs`, `configdirs`, `target_configdirs`, plus skip/noconfig filtering lists.
- Shell variables exported into sub-configures, especially `TOPLEVEL_CONFIGURE_ARGUMENTS`, platform triples, tool paths, and feature toggles.

## Control flow
The file starts by loading custom and libtool macro definitions, then initializes the configure context and canonicalizes build/host/target triplets. It normalizes configure arguments for reuse by sub-configures, discovers core toolchain helpers such as `install`, `ln`, `sed`, and `awk`, and constructs ordered directory lists for build, host, and target components.

It then processes a long series of policy decisions through `AC_ARG_ENABLE` and `AC_ARG_WITH`: system zlib/readline/zstd, newlib, offloading, linker selection, compression defaults, year-2038 support, language runtimes, and many target-specific enable/disable gates. Later sections probe compiler capabilities, bootstrap/PGO combinations, linker defaults, GMP/MPFR/MPC prerequisites, and other foundational libraries. The resulting shell variables and substitutions are propagated to the generated top-level `configure` and to subordinate configure invocations.

## Dependencies
- Autoconf, Automake/libtool m4 infrastructure.
- `config/acx.m4`, `config/override.m4`, `config/proginstall.m4`, `config/elf.m4`, `config/ax_cxx_compile_stdcxx.m4`, `config/clang-plugin.m4`, `config/gcc-plugin.m4`, `config/isl.m4`, and libtool macro files.
- Build tools and libraries probed later in the file, including C/C++ compilers, linkers, GMP/MPFR/MPC, and optional runtime/library dependencies.

## Integration points
- Drives generation of the top-level `configure` script used by GCC and sibling directories in the source tree.
- Controls which subprojects from `build_configdirs`, `configdirs`, and `target_configdirs` are configured and in what order.
- Feeds substitutions and flags into recursive `make` and subordinate configure scripts through exported variables and `AC_SUBST`.
- Encodes policy that other maintenance scripts rely on indirectly, such as bootstrap mode and enabled runtime libraries.

## Risks
- The file is large and policy-dense; small edits can silently remove a runtime, language frontend, or tool for a target.
- Comments explicitly warn about embedded tabs, so automated whitespace normalization can corrupt semantics.
- Directory ordering is dependency-sensitive; duplicate or misordered entries can create circular configuration failures.
- Many conditionals are target- and host-specific, so changes are difficult to validate without multi-platform coverage.

## Test/build signals
- Successful regeneration of the top-level `configure` script is the first signal that syntax and macro references remain valid.
- End-to-end `configure` runs across representative native, cross, bootstrap, and offload configurations exercise the branching logic.
- Build failures in omitted or newly enabled subdirectories are a strong downstream signal that directory gating logic changed incorrectly.
- Autoregen tooling under `contrib/ci-containers/autoregen/` is directly relevant when validating updates to this file.
