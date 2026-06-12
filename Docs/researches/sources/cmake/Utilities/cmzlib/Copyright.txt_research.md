# Research: sources/cmake/Utilities/cmzlib/Copyright.txt

## Purpose
This file carries the upstream zlib 1.3.1 license and attribution text that CMake redistributes alongside the vendored `cmzlib` sources.

## Important APIs/Data Structures
- No code APIs or runtime data structures exist.
- The substantive contents are the version marker (`1.3.1, January 22nd, 2024`), copyright holders, warranty disclaimer, and redistribution conditions.

## Control Flow
There is no executable control flow. The document states the rights and obligations attached to use, alteration, and redistribution of the bundled zlib code.

## Dependencies
- Referenced by `sources/cmake/Utilities/cmzlib/CMakeLists.txt` for installation.
- Semantically tied to the vendored zlib source files in the same directory.

## Integration Points
- Acts as the compliance artifact installed with `cmzlib`.
- Supports downstream packagers and redistributors that need the original zlib notice preserved.

## Risks
- If the vendored zlib sources are updated without refreshing this notice, version and licensing metadata could drift.
- Packagers relying on this install rule would lose license visibility if the file were renamed or omitted.

## Test/Build Signals
- Build-time signal is indirect: the install rule should copy this file into the documentation destination.
- No tests apply, but packaging audits and installation contents provide the relevant verification path.
