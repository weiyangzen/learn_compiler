# Research: sources/cmake/Source/cmGlobalFastbuildGenerator.cxx

## Purpose
Implements CMake’s FASTBuild backend. The file owns end-to-end generation of `fbuild.bff`, compiler and environment serialization, target graph emission, IDE project emission, clean/regeneration helpers, and build-command orchestration.

## Important APIs/data structures
- Generator lifecycle:
  - constructor `cmGlobalFastbuildGenerator(cmake*)`
  - `FindMakeProgram(...)`
  - `EnableLanguage(...)`
  - `Generate()`
  - `GenerateBuildCommand(...)`
  - `OpenBuildFileStream()` / `CloseBuildFileStream()`
- FASTBuild graph/model structs from the header used heavily here:
  - `FastbuildTarget`, `FastbuildAliasNode`, `FastbuildExecNode`
  - `FastbuildObjectListNode`, `FastbuildUnityNode`, `FastbuildLinkerNode`
  - `FastbuildCompiler`, `FastbuildCopyNode`, `IDEProjectConfig`
- Serialization helpers:
  - `WriteSettings`, `WriteEnvironment`, `WriteCompilers`, `WriteTargets`
  - `WriteExec`, `WriteObjectList`, `WriteLinker`, `WriteAlias`, `WriteCopy`
  - `WriteIDEProjects`, `WriteSolution`, `WriteXCodeTopLevelProject`
- Maintenance helpers:
  - `TopologicalSort`
  - `AddTargetAll`, `AddGlobCheckExec`
  - `WriteTargetClean`, `WriteTargetRebuildBFF`
  - `ExecuteFastbuildTarget`, `AskCMakeToMakeRebuildBFFUpToDate`

## Control flow
Construction marks the generator as FASTBuild-specific, selects the make-program finder script, and forces single-config semantics. `FindMakeProgram()` resolves `CMAKE_MAKE_PROGRAM`, executes `fbuild -version`, and extracts the version string. `EnableLanguage()` delegates to the base generator and resolves compilers for each enabled language.

`Generate()` is the main pipeline:
1. Verify the detected FASTBuild version meets the minimum requirement.
2. Capture and normalize environment state via `ProcessEnvironment()`, including `SDKROOT` and explicit override variables.
3. Open `fbuild.bff`, write helper settings and serialized environment.
4. Run the standard `cmGlobalGenerator::Generate()` path, which lets local/target generators populate internal FASTBuild target state.
5. Emit compiler definitions and the full target graph.
6. Clean stale clang-tidy export-fixes files.
7. Unless regenerating during build or inside try-compile, restat the rebuild target and optionally run FASTBuild with `-compdb` to export compile commands.

Target emission is staged. `WriteTargets()` creates marker files for noop/clean, inserts an `all` alias, topologically sorts the collected FASTBuild nodes by `PreBuildDependencies`, optionally adds a glob-check exec node derived from CMake’s glob verification manager, and serializes each node according to its type. It then emits IDE metadata, the clean target, and a dedicated `rebuild-bff` target that reruns CMake when listfiles, cache, or glob stamps change.

Serialization helpers convert CMake-side state into FASTBuild syntax while handling quoting, path conversion, placeholder expansion, optional environment blocks, distribution/caching knobs, Windows-vs-POSIX shell differences, and alias generation. `WriteCompilers()` also contains toolchain-specific logic such as automatic MSVC extra-file population and experimental FASTBuild feature toggles like light cache and deterministic paths.

`GenerateBuildCommand()` creates the user-facing build invocation, always adds `-config`, `-continueafterdbmove`, and `-showcmdoutput`, and pre-runs the internal `rebuild-bff` target outside try-compile so stale build files are refreshed before the actual build.

## Dependencies
- Common generator base: `cmGlobalCommonGenerator`.
- FASTBuild-specific collaborators: `cmFastbuildLinkLineComputer`, `cmFastbuildTargetGenerator`, `cmLocalFastbuildGenerator`.
- Core target/generator model: `cmGeneratorTarget`, `cmLocalGenerator`, `cmMakefile`, `cmState`, `cmStateSnapshot`.
- Glob verification integration: `cmGlobCacheEntry` plus `cmake` accessors for glob script/stamp/cache.
- Filesystem/process utilities: `cmGeneratedFileStream`, `cmsys::ofstream`, `cmsys::RegularExpression`, `cmSystemTools`.
- Platform APIs on Windows: COM initialization and `ShellExecuteA` for opening solutions.

## Integration points
- Inherits cache-edit and clang-tidy cleanup behavior from `cmGlobalCommonGenerator`.
- Consumes glob verification outputs to add the `glob-check` exec target.
- Works with local/target FASTBuild generators to populate `FastbuildTargets`, `Compilers`, and IDE project metadata before final serialization.
- Drives rebuild behavior by invoking CMake itself through a generated FASTBuild exec node.
- Provides an `Open()` implementation that opens generated Visual Studio solutions on Windows and delegates elsewhere.

## Risks
- This file is large and mixes model building, serialization, environment policy, IDE generation, and process execution. That concentration increases maintenance risk.
- `ExecuteFastbuildTarget()` calls `std::exit(retVal)` on failure after logging, which is aggressive inside generator code and can bypass higher-level cleanup paths.
- Version parsing depends on FASTBuild’s `-version` output format matching the regex.
- Build-file correctness depends heavily on custom quoting and placeholder escaping; regressions there can be platform-specific and hard to diagnose.
- Topological sort only considers dependencies that correspond to known generated nodes; missing edges from partially modeled state can yield valid but incomplete ordering.
- Clean-script generation is destructive and shell-specific, so incorrect `AllFilesToClean` population has direct user impact.

## Test/build signals
The file itself references several concrete validation areas:
- `RunCMake.Framework` for `SDKROOT` handling.
- `RunCMake.SymlinkTrees` for `-continueafterdbmove`.
- `RunCMake.LinkWhatYouUse` for command output visibility.
- `RunCMake.Configure` for rebuild/restat behavior.
- `RunCMake.file` for glob-check integration.
- `RunCMake.CMakePresetsPackage` for noop-file location.

Additional high-value signals are FASTBuild version rejection, compiler-family detection, successful `fbuild.bff` generation, correct `all`/`clean`/`rebuild-bff` targets, IDE project emission on Windows/macOS, and compile-commands export when `CMAKE_EXPORT_COMPILE_COMMANDS` is enabled.
