# Research: sources/cmake/Source/cmNinjaTargetGenerator.cxx

## Purpose

`cmNinjaTargetGenerator.cxx` is the core implementation of CMake's per-target Ninja backend. It owns shared behavior for all Ninja target generators: selecting the proper subclass, computing object-level flags/defines/includes, creating compiler/scanner/dyndep rules, emitting object and module build edges, exporting compile commands, managing Swift output maps, tracking per-config state, and registering extra clean files. Derived generators reuse this machinery and only add final target-specific linking or utility-target behavior.

## Important APIs and Data Structures

The file implements `cmNinjaTargetGenerator`, including the static factory `New`, the stream accessors (`GetImplFileStream`, `GetCommonFileStream`, `GetRulesFileStream`), rule-name builders (`LanguageCompilerRule`, `LanguageEmitModuleRule`, `LanguagePreprocessAndScanRule`, `LanguageScanRule`, `LanguageDyndepRule`), and the core object/build helpers.

Persistent per-configuration state lives in `Configs`, whose `ByConfig` records:

- `Objects`: compiled object outputs for later link steps
- `ScanningInfo`: per-language scan/ddi/module-map outputs used to assemble dyndep edges
- `ImportedCxxModules`: imported BMI naming metadata
- `SwiftOutputMap`: JSON object-file-map payload
- `ExtraFiles`: extra bundle/content outputs
- `MacOSXContentGenerator`: config-specific bundle content callback
- `SwiftModuleOutput`: the declared `.swiftmodule` artifact for split Swift builds

Locally, `cmNinjaRule`, `cmNinjaBuild`, `cmNinjaVars`, `ScanningFiles`, and `MacOSXContentGeneratorType` are the key structures passed to the global Ninja generator.

## Control Flow

`New(target)` picks `cmNinjaNormalTargetGenerator` for linkable targets and `cmNinjaUtilityTargetGenerator` for utility/global targets, with a special exception for interface libraries carrying C++ module sources.

Object generation has a repeatable pipeline:

1. `WriteLanguageRules` emits compile and, when needed, scan/dyndep rules for a language/configuration.
2. `WriteObjectBuildStatements` gathers custom commands and Apple content, emits phony order-only targets, writes object build edges for ordinary sources, Swift-module group edges, and BMI-only module edges, and finally emits per-language dyndep collation edges.
3. `WriteObjectBuildStatement` computes flags/defines/includes, custom lint/launcher variables, depfile bindings, precompiled-header dependencies, generated-source assumptions, dyndep scan/preprocess edges, per-source pools, language-specific implicit outputs, and the final compile build edge.

Language-specific branches are concentrated instead of split into many files. Fortran may require explicit preprocessing and special module dependency forwarding. C++ module sources get scan-driven BMI handling. Swift groups sources into one module-level compile edge and optionally a separate emit-module edge. ISPC emits headers and side-effect objects. Rust tracks per-source `RUST_EMIT`.

The file also writes `DependInfo.json` through `WriteTargetDependInfo`, exports compile commands for `CMAKE_EXPORT_COMPILE_COMMANDS`, and uses `EmitSwiftDependencyInfo`/`GenerateSwiftOutputFileMap` to maintain Swift's JSON output map.

## Dependencies

This implementation depends on almost every layer of CMake's generation model:

- target metadata: `cmGeneratorTarget`, file sets, imported C++ module lookup, target dependencies
- local/global generator services: `cmLocalNinjaGenerator`, `cmGlobalNinjaGenerator`, `cmGlobalCommonGenerator`
- rule expansion and path formatting: `cmRulePlaceholderExpander`, `cmOutputConverter`, `cmSystemTools`
- dynamic dependency metadata: `cmDyndepCollation`, `cmBuildDatabase`
- JSON support for Swift and target dependency info

## Integration Points

This is the handoff point between target metadata and concrete Ninja syntax. Derived target generators rely on `Configs[config].Objects`, `ScanningInfo`, and `SwiftModuleOutput` when constructing link edges. The global Ninja generator relies on this file to populate rules, build edges, compile-commands output, byproducts for cleaning, and macOS bundle content copies. Dependency scanners consume `DependInfo.json` and the `.dd` dyndep edges it emits.

## Risks

The file combines many language and platform branches, so regressions can be highly localized and easy to miss. Response-file policy, depfile format selection, source preprocessing requirements, dyndep ordering, and split/non-split Swift behavior all change build-graph shape. The code also depends on correct sequencing: `ScanningInfo` must be accumulated before dyndep emission, `Objects` must be populated before link generation, and bundle content callbacks must use matching file-config logic to avoid duplicate outputs in multi-config builds.

## Test/Build Signals

High-value signals are generated rule/build correctness rather than unit-return values: correct object outputs, depfiles, `.ddi`/`.dd`/`Modules.json` files, Swift output-file-map JSON, compile-command export entries, and clean-target byproducts. Configuration-time failures such as invalid C++ module source classification or missing Swift compile mode under CMP0157 are intentional diagnostics. Platform-specific build coverage for Fortran modules, C++20 modules, Swift, ISPC, and Windows/MSVC depfile behavior is especially important because most complexity in this file is feature-conditional.
