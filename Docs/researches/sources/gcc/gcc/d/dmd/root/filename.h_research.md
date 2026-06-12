# Research: sources/gcc/gcc/d/dmd/root/filename.h

## Purpose
Declares the front-end path and filename utility API used for source discovery, extension handling, path splitting, canonicalization, and output-path construction.

## Important APIs/data structures
`Strings` aliases `Array<const char *>`. `FileName` wraps a `DString` and exposes creation/comparison helpers plus utilities such as `absolute`, `toAbsolute`, `ext`, `removeExt`, `name`, `path`, `combine`, `appendSplitPath`, `defaultExt`, `forceExt`, `equalsExt`, `searchPath`, `exists`, `ensurePathExists`, `canonicalName`, `free`, and `toChars`.

## Control flow
Callers construct or pass raw file names, normalize/search them through static helpers, and store the resulting paths in `FileName`-typed module/output fields. Path splitting also feeds import lookup arrays.

## Dependencies
Depends on `array.h` and `dcompat.h`.

## Integration points
`globals.h` uses `FileName` heavily in compiler parameters and module paths. `module.h` stores source/object/header/doc filenames directly. Import-path handling also relies on `Strings`.

## Risks
Path logic is platform-sensitive and string-based. Mis-handling extensions, absolute/relative paths, or canonicalization can break imports or direct outputs to unexpected locations.

## Test/build signals
Signals include correct import-file discovery, stable output path generation, and platform-appropriate handling of extensions and canonical names.
