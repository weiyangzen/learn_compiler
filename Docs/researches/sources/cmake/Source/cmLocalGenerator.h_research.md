# Research: sources/cmake/Source/cmLocalGenerator.h

## Purpose

`cmLocalGenerator.h` defines the directory-level generator contract for CMake backends. It exposes the public and protected surface that concrete local generators use to translate a `cmMakefile` subtree into backend-specific build files. The header is not just a thin declaration file; it reveals the subsystem boundaries: flag computation, include/define handling, target discovery, custom command registration, install/test generation, object naming, diagnostic routing, and source-group indexing.

## Important APIs and Data Structures

- `cmLocalGenerator` inheritance from `cmOutputConverter`: local generators inherit shell/path conversion behavior and extend it with build-system-specific logic.
- Lifecycle/customization points:
  - `Generate()`
  - `ComputeHomeRelativeOutputPath()`
  - `AddHelperCommands()`
  - `CreateRulePlaceholderExpander(...)`
  - `GetTargetDirectory(...)`
  - `ComputeObjectFilenames(...)`
  - `AddXCConfigSources(...)`
  - `GetTargetFortranFlags(...)`
  - `GetLinkDependencyFile(...)`
- Generation helpers:
  - `GenerateInstallRules()`
  - `GenerateTestFiles()`
  - `ComputeTargetManifest()`
  - `ComputeTargetCompileFeatures()`
  - `TraceDependencies()`
  - `ResolveSourceGroupGenex()`
- Compile/link assembly surface:
  - `AddLanguageFlags(...)`
  - `AddArchitectureFlags(...)`
  - `AddFeatureFlags(...)`
  - `GetIncludeFlags(...)`
  - `GetTargetFlags(...)`
  - `GetTargetCompileFlags(...)`
  - `GetTargetDefines(...)`
  - `GetStaticLibraryFlags(...)`
  - `GetDeviceLinkFlags(...)`
- Custom command/output APIs:
  - `AddCustomCommandToTarget(...)`
  - `AddCustomCommandToOutput(...)`
  - `AddUtilityCommand(...)`
  - `ExpandCustomCommandOutputGenex(...)`
  - `AddTargetByproducts(...)`
  - `AddSourceOutputs(...)`
  - `GetSourcesWithOutput(...)`
  - `GetSourceFileWithOutput(...)`
- Object/source organization APIs:
  - `GetObjectOutputRoot(...)`
  - `GetObjectFileNameWithoutTarget(...)`
  - `GetCustomObjectFileName(...)`
  - `ComputeShortTargetDirectory(...)`
  - `ComputeSourceGroupSearchIndex()`
  - `FindSourceGroup(...)`
- Key data structures:
  - `cmSourcesWithOutput`: ties an output path to either a target byproduct or a source-backed custom command.
  - `GeneratorTargetVector`, `GeneratorTargetMap`: local and imported generator-target indexes.
  - `OutputToSourceMap`: private fast lookup of generated outputs to owning source/target metadata.
  - `UniqueObjectNamesMap`: object file collision-avoidance store.
  - `SourceGroupMap`: optional source-group acceleration cache.
  - Unity-build helper structs `UnityBatchedSource` and `UnitySource`.

## Control Flow

1. A `cmGlobalGenerator` constructs a concrete `cmLocalGenerator` subclass for each directory snapshot.
2. Backend code invokes the virtual surface beginning with `Generate()`, while shared directory-wide preparation passes such as tests, installs, target manifests, dependency tracing, and compile-feature computation are provided by the base class.
3. During generation, backend implementations query the base class for normalized compile/link flags, include directories, defines, object file names, source groups, and custom-command ownership.
4. Custom command and byproduct registration feeds the private output map, enabling later dependency resolution and output lookups.
5. Protected hooks let subclasses override include-reference conversion, install setup, target directories, object naming policy, and certain language/backend-specific behaviors without reimplementing the broader bookkeeping layer.

## Dependencies

- Declared collaborators include `cmGlobalGenerator`, `cmMakefile`, `cmGeneratorTarget`, `cmTarget`, `cmSourceFile`, `cmSourceGroup`, `cmRulePlaceholderExpander`, `cmComputeLinkInformation`, `cmLinkLineComputer`, `cmLinkLineDeviceComputer`, and `cmCustomCommand`.
- The header pulls in policy, diagnostics, state snapshot, generator options, message types, output conversion, and custom command type definitions.
- It depends heavily on CMake's backtrace-bearing string container pattern (`BT<std::string>`) and state abstractions such as `cmStateSnapshot`, `cmStateEnums::IntermediateDirKind`, and `cmValue`.

## Integration Points

- Concrete local generator subclasses, including platform/backend specializations such as Green Hills, makefile, ninja, or IDE generators, derive from this class and override only the pieces that differ.
- `cmMakefile` provides the raw directory model; `cmLocalGenerator` turns that into build-generator semantics.
- `cmGlobalGenerator` supplies global policy, target ordering, path strategy, and backend capabilities, which this interface exposes through many helper methods.
- Higher-level command implementations use the custom command and utility-target APIs declared here to inject generated outputs into the local build graph.

## Risks

- The header exposes a very broad interface surface, which makes subclassing powerful but increases coupling: backend subclasses can depend on many subtle contracts from the base implementation.
- Public/protected methods span many concerns, from diagnostics to object naming to linker flags, so changes in the base implementation can have wide behavioral impact across unrelated generators.
- Several methods are virtual with default no-op or placeholder behavior (`Generate`, `AddHelperCommands`, `ComputeObjectFilenames`, dependency updates). A subclass that misses an expected override may compile cleanly but generate incomplete backend state.
- Private maps such as `OutputToSourceMap` and `UniqueObjectNamesMap` are central correctness mechanisms; misuse through public registration APIs can create hidden graph inconsistencies.

## Test and Build Signals

- The interface itself signals expected validation points: methods for issuing messages/diagnostics, policy warnings, and source/output lookup imply that subclasses should route failures through common infrastructure instead of ad hoc logging.
- Presence of dedicated APIs for install/test/evaluation-file generation indicates that successful directory generation should leave concrete artifacts, not just in-memory state.
- The declaration of both fast lookup maps and backward-compatible linear fallbacks suggests regression risk around path canonicalization and relative-vs-absolute lookup behavior; those are likely high-value build verification areas.
- No direct tests are embedded in the header. Build confidence comes from subclasses successfully implementing this contract and the base implementation producing stable artifacts and diagnostics during configure/generate phases.
