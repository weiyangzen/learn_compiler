# Research: sources/distcc/update-distcc-symlinks.py

## Purpose
Maintains the distcc masquerade directory by scanning the system for installed compiler command names and creating or removing symlinks that point those names at the `distcc` wrapper binary.

## Important APIs/Data Structures
- Global sets `old_symlinks` and `new_symlinks` track currently present versus desired entries.
- Discovery helpers: `consider()`, `consider_gcc()`, `consider_clang()`, `sloppy_listdir()`, and `scan_gcc_libexec()`.
- `GCC_LIBEXEC_DIRS` and `standard_names` encode the scan surface for common native and cross compiler names.

## Control Flow
- Ensures `@prefix@/lib/distcc` exists.
- Seeds standard command names (`cc`, `c++`, `c89`, `c99`), GCC/G++ variants, and clang variants discovered under `/usr/lib`.
- Walks GCC libexec-style directory trees to infer target-prefixed and version-suffixed compiler frontends.
- Scans the masquerade directory, deletes broken/inaccessible symlinks, removes obsolete symlinks, and creates any missing desired links to `../../bin/distcc`.

## Dependencies
- Standard-library modules: `subprocess`, `string`, `os`, `stat`, and `re`, though only `os`/`stat` are materially used in the shown code.
- Depends on host filesystem conventions for `/usr/bin`, `/usr/lib`, `/usr/lib/gcc*`, and the configured install prefix.

## Integration Points
- Supports distcc masquerade mode by making compiler invocations resolve to the distcc wrapper automatically.
- The `@prefix@` placeholder indicates this script is installed through a configure/substitution step rather than used raw from source.

## Risks
- Assumes Linux-like filesystem layout; non-standard compiler installation paths will be missed.
- Any executable name found in `/usr/bin` is symlinked without deeper validation that it is a compiler frontend.
- The scan mutates the install tree directly, so misconfiguration of `distcc_dir` can remove or create unintended symlinks.

## Test/Build Signals
- Not referenced by the listed test suite directly.
- Build/install correctness is mostly signaled by successful prefix substitution and by the resulting symlink set matching the local toolchain inventory.
