# Research: sources/cmake/Source/cmOSXBundleGenerator.h

## Purpose

`cmOSXBundleGenerator.h` declares the helper object that encapsulates Apple bundle/framework layout logic for CMake generators. It separates macOS-specific directory creation and content placement from the rest of target generation so backends can reuse one bundle policy implementation.

## Important APIs and Data Structures

The main type is `cmOSXBundleGenerator`. Its public surface includes:

- creation helpers: `CreateAppBundle`, `CreateFramework`, `CreateCFBundle`
- content handling helpers: `GenerateMacOSXContentStatements`, `InitMacOSXContentDirectory`
- `SetMacContentFolders` to inject shared tracking state from the owning generator

Two nested abstractions are important:

- `SkipParts`, which lets callers selectively suppress `Info.plist` or text-stub work for frameworks
- `MacOSXContentGeneratorType`, an abstract callback that backends implement to decide how a source file mapped to a package location should become a build action

Internal state is minimal but central: pointers to the owning target/generator context plus the shared `MacContentFolders` set.

## Control Flow

The declaration implies two cooperating control flows:

1. top-level target generation calls one of the bundle/framework creation helpers to establish output layout
2. later, source scanning calls `GenerateMacOSXContentStatements`, which delegates individual content files to a backend-specific `MacOSXContentGeneratorType`

This split keeps bundle directory policy and build-edge emission decoupled.

## Dependencies

The header depends only on forward declarations plus standard containers/strings. That is deliberate because the actual Apple-specific work is implemented in the `.cxx` file and consumed from multiple generator components.

## Integration Points

The callback interface is the key integration point. Target generators such as the Ninja backend can supply a `MacOSXContentGeneratorType` implementation that converts a bundle content decision into the generator's own representation of copy/build edges. The header also exposes `SetMacContentFolders`, which allows the owner to share framework content-folder state across bundle preparation and later symlink generation.

## Risks

The abstract callback makes the helper flexible, but it also means correctness depends on caller cooperation: callers must set `MacContentFolders`, provide a valid callback, and invoke helpers in the right order. The default `SkipParts` values are another subtle contract, especially `TextStubs = true`, because callers must opt out when they actually want framework text-stub symlinks.

## Test/Build Signals

At the interface level, the strongest signals are successful compilation of callback implementations and correct end-to-end bundle content placement in generators that use the helper. Regression tests should cover app bundles, frameworks, CFBundles, and framework content-folder combinations because those are the public roles declared here.
