# Research: sources/cmake/Source/cmGlobalFastbuildGenerator.h

## Purpose
Declares the FASTBuild global generator, its internal graph/data model, and the serialization/build orchestration hooks needed to emit `fbuild.bff` and related auxiliary artifacts.

## Important APIs/data structures
- Macro constants define FASTBuild-specific placeholder names, alias suffixes, script names, and built-in target names such as `all`, `clean`, `rebuild-bff`, and `glob-check`.
- Core enums and structs:
  - `FastbuildTargetDepType`, `FastbuildTargetDep`
  - `FastbuildTargetType`
  - `FastbuildTargetBase`
  - `FastbuildAliasNode`, `FastbuildExecNode`, `FastbuildCompiler`
  - `FastbuildObjectListNode`, `FastbuildUnityNode`
  - `IDEProjectConfig`, `IDEProjectCommon`, `XCodeProject`, `VCXProject`
  - `FastbuildLinkerNode`, `FastbuildCopyNode`, `FastbuildExecNodes`
  - `FastbuildTarget`
- Major public methods:
  - generator registration and lifecycle (`NewFactory`, `Generate`, `FindMakeProgram`, `EnableLanguage`, `GenerateBuildCommand`)
  - generator capabilities (`IsFastbuild`, `IsMultiConfig`, `SupportsCustomCommandDepfile`, `IsIPOSupported`)
  - output helpers (`OpenBuildFileStream`, `CreateLinkLineComputer`, `Open`)
- Private and protected helpers define the full emission pipeline, IDE generation, target insertion, cleanup handling, rebuild/glob support, and logging.

## Control flow
The header makes the generator architecture explicit:
- local/target generators populate in-memory FASTBuild nodes,
- helper methods serialize those nodes into build-file syntax,
- special targets are added for aggregate builds, cleanup, glob verification, and build-file regeneration,
- optional IDE metadata is emitted alongside the core FASTBuild graph.

The `AddTarget` template also reveals an important behavioral rule: duplicate generated command nodes are de-duplicated by name, and conflicting dependency sets are intersected rather than merged.

## Dependencies
- Inherits from `cmGlobalCommonGenerator`.
- Uses `cmGeneratedFileStream`, `cmBuildOptions`, and `cm::optional`.
- Relies on standard associative containers and `assert`.
- Forward-declares FASTBuild-specific and generic generator classes.

## Integration points
- The header is the contract shared by the FASTBuild global generator, local generator, and target generator layers.
- It exposes hooks for CMake driver integration (`Open`, `GenerateBuildCommand`, target-name overrides) and for link-line computation.
- `GetConfigNames()` and IDE project structures bridge the core build graph with auxiliary Visual Studio/Xcode output.

## Risks
- The header contains a large amount of policy and model shape, which increases coupling between all FASTBuild-related implementation files.
- Many behaviors depend on naming conventions encoded as macros; accidental drift in one location can break aliases or helper targets globally.
- The duplicate-target intersection policy in `AddTarget` is subtle and could hide dependency information loss if node naming is not unique enough.

## Test/build signals
Compile-time signals include correct inheritance and compatibility with helper classes like `cmFastbuildTargetGenerator`. Functional signals include correct serialization of every node type, correct built-in target names, and stable behavior of deduplication and topological ordering.
