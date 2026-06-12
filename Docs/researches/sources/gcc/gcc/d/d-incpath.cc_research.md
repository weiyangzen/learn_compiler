# Research: sources/gcc/gcc/d/d-incpath.cc

## Purpose
This file builds the effective import search paths for the D frontend by combining user-provided import paths with GCC's relocated/default include directories and D-specific `/d` suffix handling.

## Important APIs/data structures
- `prefixed_path(const char *path, const char *iprefix)`: rewrites configured include roots under relocation or `-iprefix`.
- `add_globalpaths(Strings &paths)`: resolves and appends module import directories to `global.path`.
- `add_filepaths(Strings &paths)`: resolves and appends string-import directories to `global.filePath`.
- `add_import_paths(const char *iprefix, const char *imultilib, bool stdinc)`: top-level path assembly routine.
- Uses DMD `Strings`, `FileName`, and global path vectors in `global`.

## Control flow
If standard includes are enabled, `add_import_paths()` walks GCC's `cpp_include_defaults`, skips C++-only entries, relocates or prefixes paths as needed, appends `/d`, filters duplicates against `global.params.imppath`, and prepends multilib-specific variants when requested. It then splits each logical import path entry into concrete directories and feeds them through `add_globalpaths()` and `add_filepaths()`, which canonicalize paths with `lrealpath()` and skip nonexistent entries.

## Dependencies
- DMD global state from `dmd/globals.h`.
- Runtime/GC declarations from `d-frontend.h`.
- GCC preprocessor include defaults and relocation helpers from `cppdefault.h`.

## Integration points
- Called during `d_init()` in `d-lang.cc` after target/version initialization.
- Populates search paths used later by module loading and string-import resolution.

## Risks
- Relocation logic mirrors GCC include-path behavior and can drift if GCC-side conventions change.
- Duplicate filtering only checks `global.params.imppath`, not final canonicalized paths, so semantically equivalent paths may still duplicate.
- Missing or malformed multilib suffixes can silently suppress standard library discovery.

## Test/build signals
- Module import resolution for standard library packages and string imports depends on this file.
- Relocated compiler installs and multilib layouts are the strongest environment-level test cases.
