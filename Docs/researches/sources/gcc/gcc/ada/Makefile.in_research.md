# Research: sources/gcc/gcc/ada/Makefile.in

## Purpose

`sources/gcc/gcc/ada/Makefile.in` is a minimal wrapper makefile fragment for the Ada subtree. Its only job is to normalize `srcdir` and include the real Ada interface makefile fragments from possible relative locations.

## Important APIs/data structures

- `srcdir = @top_srcdir@`: substituted by configure so included fragments interpret the source root as GCC's top `gcc` directory rather than the Ada subdirectory.
- `-include ./gcc-interface/Makefile`
- `-include ../gcc-interface/Makefile`

These two optional includes are effectively the file's only control surface.

## Control flow

- Set `srcdir` to the configured top source directory.
- Attempt to include `gcc-interface/Makefile` in the current directory.
- If that is absent, also attempt to include `../gcc-interface/Makefile`.

The leading `-include` suppresses errors when a candidate path is missing, so the logic is "first existing include wins, but both are tolerated."

## Dependencies

- Depends on Autoconf substitution for `@top_srcdir@`.
- Depends on one of the `gcc-interface/Makefile` paths existing in the build arrangement.
- Consumed by `make`; no direct compiler/runtime dependencies appear in this file.

## Integration points

- Serves as the Ada makefile entry shim that hands control to the generated or staged `gcc-interface/Makefile`.
- The comment explicitly documents a contract: all included fragments assume `$(srcdir)` points at the GCC directory, not the language-specific subdirectory.

## Risks

- If neither include path exists, the file silently does almost nothing because `-include` suppresses failure.
- The correctness of downstream path resolution depends entirely on the `srcdir` convention called out in the comment.

## Test/build signals

- The file has no explicit test targets.
- The primary build signal is whether one of the optional include paths resolves and exposes the actual Ada build rules.
- A misconfigured tree would likely surface later as missing targets rather than at this include shim.
