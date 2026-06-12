# Research: sources/cmake/Source/cmNinjaNormalTargetGenerator.cxx

## Purpose

`cmNinjaNormalTargetGenerator.cxx` implements Ninja generation for CMake "normal" build targets: executables, shared/static/module libraries, object libraries, and the special interface-library-with-C++-modules case. It layers target-specific link and device-link behavior on top of `cmNinjaTargetGenerator`, writes per-language rules, emits object build statements for each participating configuration, and then produces the final link, symlink, bundle, import-library, and cleanup edges that make the target visible in Ninja's graph.

## Important APIs and Data Structures

The file is driven by `cmNinjaNormalTargetGenerator`, whose main state comes from the base class plus the local `DeviceLinkObject` path used to thread CUDA device-link outputs into the final link. The key naming helpers are `LanguageLinkerRule`, `LanguageLinkerDeviceRule`, `LanguageLinkerCudaDeviceRule`, `LanguageLinkerCudaDeviceCompileRule`, `LanguageLinkerCudaFatbinaryRule`, and `TextStubsGeneratorRule`; together they define deterministic Ninja rule names per target/configuration.

Important build-graph payloads are `cmNinjaRule`, `cmNinjaBuild`, `cmNinjaVars`, and `cmGlobalNinjaGenerator::CCOutputs`. The implementation also depends heavily on `cmGeneratorTarget::Names` for output/symlink naming, `cmComputeLinkInformation` and `cmLinkLineComputer` for link inputs and flags, and `cmOSXBundleGenerator` for app/framework/CFBundle layout work.

## Control Flow

`Generate(config)` is the entry point. It validates that the target has a usable linker language unless it is a pure interface target, writes language rules, emits object build statements for each cross-config file configuration, and then dispatches by target type:

- object libraries call `WriteObjectLibStatement`
- interface libraries with C++ modules call `WriteCxxModuleLibraryStatement`
- all other normal targets call `WriteDeviceLinkStatement` and `WriteLinkStatement`

`WriteLinkStatement` is the main path for final target emission. It computes real and symlinked output names, lets `cmOSXBundleGenerator` create bundle/framework directory scaffolding on Apple platforms, collects explicit object dependencies, adds link dependencies, computes target/link flags, expands pre-link and post-build custom commands, decides whether Ninja should use response files, writes the final link edge, and optionally writes follow-up symlink or text-stub edges.

CUDA separable compilation adds a parallel path. `WriteDeviceLinkStatement` first determines whether device linking is required. Clang-based CUDA uses `WriteDeviceLinkRules` plus `WriteDeviceLinkStatements` to build per-architecture cubins, combine them into a fatbinary, and compile a registration stub. NVIDIA's path uses `WriteNvidiaDeviceLinkStatement` and `WriteNvidiaDeviceLinkRule`, feeding the produced device-link object back into the final link edge through `DeviceLinkObject`.

## Dependencies

This implementation depends on the broader Ninja generator stack:

- `cmNinjaTargetGenerator` for object compilation, config bookkeeping, response-file utilities, and exported compile commands
- `cmGlobalNinjaGenerator` and `cmLocalNinjaGenerator` for file streams, target aliases, command-line construction, and build-edge emission
- `cmGeneratorTarget`, `cmComputeLinkInformation`, `cmLinkLineComputer`, and `cmNinjaLinkLineDeviceComputer` for target metadata and platform-specific link lines
- `cmOSXBundleGenerator` for Apple bundle/framework preparation
- `cmCustomCommandGenerator` and generator expressions for pre/post build command materialization

## Integration Points

The file is where compiled objects become user-visible target artifacts. It integrates object outputs from the base generator, custom-command byproducts, imported libraries, symlink aliases, Swift module outputs, Rust one-step build/link behavior, CUDA device-linking, AIX export handling, and Apple text-stub generation into one final Ninja target graph. It also updates the global clean target bookkeeping and target alias table.

## Risks

The main risks are graph duplication and output collisions across configurations, because the file must suppress duplicate edges when different `fileConfig` values map to the same artifact paths. Platform-specific logic is dense: Apple bundle layout, Windows import libraries/PDBs, GCC-on-Windows slash normalization, Rust single-step linking, Swift split vs non-split builds, and CUDA compiler-specific device linking all branch differently. Response-file behavior is also subtle because the implementation may place objects and libraries either directly on the command line or inside `.rsp` files depending on toolchain capabilities.

## Test/Build Signals

Useful signals are configuration-time failures such as missing linker language, interface libraries without module sources, or CUDA Clang targets lacking `CUDA_ARCHITECTURES`. Build-graph signals include creation of expected link/device-link rules, correct symlink/text-stub outputs, correct clean-target byproducts, and absence of duplicate build edges in multi-config or cross-config builds. Platform-focused tests around Swift, Rust, Apple bundles/frameworks, Windows import libraries, and CUDA separable compilation are the highest-value regression detectors for this file.
