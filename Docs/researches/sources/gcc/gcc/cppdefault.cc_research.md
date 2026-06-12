# Research: sources/gcc/gcc/cppdefault.cc

## Purpose
`cppdefault.cc` defines GCC's default include-search directory table and a small relocation check used by the preprocessor/toolchain startup logic. It translates configure-time directory macros into a runtime-visible `cpp_include_defaults[]` array and exposes configured prefix strings for path rewriting.

## Important APIs/data structures
- `const struct default_include cpp_include_defaults[]`: canonical default include search list assembled from configure macros such as `GPLUSPLUS_INCLUDE_DIR`, `GCC_INCLUDE_DIR`, `FIXED_INCLUDE_DIR`, and `NATIVE_SYSTEM_HEADER_DIR`.
- Exported path constants:
  - `cpp_GCC_INCLUDE_DIR`
  - `cpp_GCC_INCLUDE_DIR_len`
  - `cpp_PREFIX`
  - `cpp_PREFIX_len`
  - `cpp_EXEC_PREFIX`
  - `gcc_exec_prefix`
- `bool cpp_relocated(void)`: caches whether `GCC_EXEC_PREFIX` is set and therefore the toolchain should treat itself as relocated.
- The layout of each include entry is defined in [sources/gcc/gcc/cppdefault.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppdefault.h:1).

## Control flow
Most of the file is static data assembly under preprocessor conditionals:
1. Configure-time macros decide which include directories are present.
2. Each selected directory becomes a `default_include` entry with flags for C++-only use, sysroot prefixing, and multilib/multiarch behavior.
3. `cpp_relocated` performs a one-time environment-variable check, caches the result in a static `relocated` sentinel, and updates the exported `gcc_exec_prefix`.

The runtime control flow is minimal; the substantive logic is in compile-time construction of the default directory table.

## Dependencies
- Includes `tm.h` for target/configure directory macros.
- Includes [sources/gcc/gcc/cppdefault.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppdefault.h:1) for the shared `default_include` structure and exported declarations.
- Depends heavily on configure-provided macros such as `PREFIX`, `STANDARD_EXEC_PREFIX`, `GPLUSPLUS_INCLUDE_DIR`, and related sysroot/multilib knobs.

## Integration points
- Consumed by GCC preprocessing and driver/path logic when constructing the default header search path.
- The `component` field is documented as feeding `update_path` in `prefix.cc`, so path canonicalization/relocation logic outside this file relies on the exact strings stored here.
- `cpp_relocated` ties environment-based relocation detection into that path resolution pipeline.

## Risks
- The include search contract is highly platform- and configure-sensitive; small macro changes can reorder or drop directories in ways that only surface on specific target layouts.
- Some directories intentionally appear twice with different multilib/multiarch handling, so refactors that deduplicate entries could silently break path precedence.
- `cpp_relocated` caches the environment lookup once per process; code expecting dynamic changes to `GCC_EXEC_PREFIX` after startup would not see them.
- The comment notes relocated toolchains ignore standard include directories; misuse can produce missing-system-header failures that look unrelated to preprocessing.

## Test/build signals
- Build signal: correctness is mostly determined by configure headers and successful compilation under many target triples.
- Behavioral signals come from include-search tests, driver/preprocessor relocation tests, sysroot/multilib path resolution, and C++ standard library selection behavior.
- Failures usually appear as wrong header precedence or missing headers rather than direct faults in this translation unit.
