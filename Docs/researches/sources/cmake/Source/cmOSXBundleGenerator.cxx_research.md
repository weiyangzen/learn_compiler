# Research: sources/cmake/Source/cmOSXBundleGenerator.cxx

## Purpose

`cmOSXBundleGenerator.cxx` implements the Apple-bundle layout helper used by multiple generators. It creates directory scaffolding and metadata files for application bundles, frameworks, and CFBundles, and it also emits content-copy targets for sources that should live under `Contents/...`, `Headers`, `Resources`, or other macOS bundle subdirectories.

## Important APIs and Data Structures

The implementation centers on `cmOSXBundleGenerator`, which stores pointers to the owning `cmGeneratorTarget`, `cmMakefile`, `cmLocalGenerator`, and a shared `MacContentFolders` set used to remember which top-level framework content directories are in use.

Important APIs are:

- `MustSkip()` to suppress bundle work when output files are not well defined
- `CreateAppBundle`, `CreateFramework`, `CreateCFBundle` for top-level structure creation
- `GenerateMacOSXContentStatements` to scan target sources for non-normal macOS package locations
- `InitMacOSXContentDirectory` to create and register a specific content folder

The `SkipParts` parameter in `CreateFramework` controls whether framework `Info.plist` or text-stub symlink creation should be skipped.

## Control Flow

All public entry points begin by checking `MustSkip()`, making the helper safe to construct eagerly even when the target should not emit Apple bundle outputs.

`CreateAppBundle` computes the bundle and content directories, creates the top-level directory, generates `Info.plist`, and returns the executable-containing directory through the mutable `outpath`.

`CreateFramework` is more involved:

1. compute content and full framework directories
2. optionally generate a framework `Info.plist`, placing it under `Resources` on non-embedded Apple platforms
3. for embedded platforms, stop after plist generation
4. for macOS frameworks, create `Versions`, `Versions/<Current>`, and top-level symlinks for the library, optional text stub, and any content folders actually used (`Resources`, `Headers`, `PrivateHeaders`)

`GenerateMacOSXContentStatements` scans source files and invokes the supplied callback only for sources whose target flags classify them as non-normal bundle content. `InitMacOSXContentDirectory` creates the requested package-relative directory and records only its first path component in `MacContentFolders`, because framework symlink generation only needs to know which top-level content directories exist.

## Dependencies

The file depends on `cmGeneratorTarget` for all Apple-specific path calculations, `cmLocalGenerator` for `Info.plist` generation, `cmMakefile` for output registration and platform queries, and `cmSystemTools` for actual directory and symlink filesystem operations.

## Integration Points

This helper is used by Ninja target generators and likely other backends to standardize Apple bundle behavior. Its directory and symlink creation feeds directly into final target layout, while `GenerateMacOSXContentStatements` hands per-source bundle content back to a caller-provided generator-specific callback. That callback integration is what lets the Ninja backend convert bundle content into actual build edges rather than immediate copies.

## Risks

The file mixes immediate filesystem side effects with generated build-graph coordination, which can be fragile in multi-config or repeated generation scenarios. Framework symlink layout is particularly sensitive to top-level content folder tracking and to whether the target is embedded Apple vs full macOS. Another subtlety is `MustSkip()`: callers may assume bundle helpers always run, but the code intentionally becomes a no-op when the target lacks well-defined output files.

## Test/Build Signals

Useful signals include correct bundle/framework directory creation, generated `Info.plist` files, presence or absence of `Versions` symlinks depending on platform, and correct inclusion of only the content folders actually referenced by target sources. Multi-config Apple framework tests and targets that mix `Resources`, `Headers`, and `PrivateHeaders` are the strongest coverage for this implementation.
