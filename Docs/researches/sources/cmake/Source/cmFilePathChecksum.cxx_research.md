# Research: sources/cmake/Source/cmFilePathChecksum.cxx

## Purpose
This file implements reproducible path-derived checksums for a file's parent directory. The goal is to make generated identifiers stable across separate source/build trees by hashing a relative path anchored to known project directories instead of absolute filesystem locations.

## Important APIs/Data Structures
- Constructors either accept four directory roots explicitly or derive them from a `cmMakefile`.
- `setupParentDirs` stores real-path versions of current source, current binary, project source, and project binary roots, each paired with a stable seed label.
- `get` computes the full Base32-encoded SHA-256 checksum.
- `getPart` truncates the checksum to a caller-selected prefix, defaulting to `partLengthDefault`.

## Control Flow
`setupParentDirs` canonicalizes the four parent roots. `get` canonicalizes the input file path, finds the first matching parent directory from the ordered list, falls back to the filesystem root when none match, computes the relative path from that parent to the file's containing directory, hashes `seed + relative_path`, and Base32-encodes the bytes. `getPart` simply returns a prefix of that full checksum.

## Dependencies
The implementation depends on `cmMakefile` for directory discovery, `cmSystemTools` and `cmsys::SystemTools` for path normalization and relativity, `cmCryptoHash` for SHA-256, and `cmBase32Encoder` for textual encoding.

## Integration Points
The class is a utility component that can be instantiated directly with directory roots or through a live `cmMakefile`. Its output is suitable for generated names that need to remain stable between different build locations.

## Risks
Parent-directory ordering matters because the first matching root wins. Real-path canonicalization means symlink resolution can intentionally change the anchor relationship. Fallback to filesystem root preserves determinism but may make unrelated external files collide more easily than project-anchored files.

## Test/Build Signals
Tests should cover source-versus-build tree stability, fallback behavior for external files, truncated checksum output, and path canonicalization through symlinks. Build sensitivity comes from the hashing and path-normalization helpers.
