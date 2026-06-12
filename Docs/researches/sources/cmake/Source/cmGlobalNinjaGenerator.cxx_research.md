# Research: sources/cmake/Source/cmGlobalNinjaGenerator.cxx

## Purpose
`cmGlobalNinjaGenerator.cxx` implements the concrete behavior of CMake's Ninja global generator. The file is responsible for translating CMake's global build graph into `build.ninja` plus auxiliary Ninja files, probing the installed Ninja tool for feature support, encoding paths and literals into Ninja-safe syntax, and synthesizing command lines used when CMake later invokes Ninja to build targets. It also owns maintenance tasks around regeneration metadata, depfiles, clean targets, compile command capture, and support checks for language-specific features such as Fortran dyndeps and C++20 modules.

## Important APIs and data structures
- `cmGlobalNinjaGenerator::Generate()`: central generation entry point. It validates the detected Ninja version, opens output streams, clears cached dependency-closure state, delegates graph emission to the base generator flow, writes post-pass metadata targets, and finalizes streams and metadata cleanup.
- `cmGlobalNinjaGenerator::FindMakeProgram(cmMakefile*)`: reads `CMAKE_MAKE_PROGRAM`, runs `ninja --version`, stores `NinjaCommand` and `NinjaVersion`, and derives feature flags through `CheckNinjaFeatures()`.
- `cmGlobalNinjaGenerator::CheckNinjaFeatures()`: computes boolean capability flags such as `NinjaSupportsConsolePool`, `NinjaSupportsImplicitOuts`, `NinjaSupportsDyndepsCxx`, `NinjaSupportsRestatTool`, and Windows code-page handling support.
- `cmGlobalNinjaGenerator::GenerateBuildCommand(...)`: produces the runtime build invocation CMake uses to call Ninja, including `-j`, verbosity, per-config file arguments, caller-supplied `makeOptions`, and explicit target names.
- `cmGlobalNinjaGenerator::WriteBuild(...)`, `WriteRule(...)`, `WriteVariable(...)`, `WriteInclude(...)`, `WriteDefault(...)`: low-level emitters for Ninja syntax. These functions enforce basic structural validity and perform response-file selection when command lines exceed a limit.
- `cmGlobalNinjaGenerator::WriteCustomCommandBuild(...)`: converts custom commands into Ninja `build` edges, handling depfiles, `restat`, console pool selection, job pools, and config-specific output streams.
- `cmGlobalNinjaGenerator::AddRule(...)`: deduplicates rule emission and tracks command length in `RuleCmdLength`, which later informs response-file heuristics.
- Encoding helpers: `EncodeRuleName`, `EncodeLiteral`, `EncodePath`, `ConvertToNinjaPath`, and `ConvertToNinjaAbsPath` convert CMake-side paths and strings into Ninja-safe representations. Windows-specific behavior distinguishes GCC-like toolchains from MSVC-style path conventions.
- `CleanMetaData()`: runs `ninja -t recompact` and `ninja -t restat` under guarded conditions to keep Ninja’s metadata databases consistent after generation.
- Important state:
  - `BuildFileStream`, `RulesFileStream`, `CompileCommandsStream`: persistent output streams for manifest, rules, and compile commands.
  - `Rules` and `RuleCmdLength`: deduplication and response-file support bookkeeping.
  - `Configs`: per-config state containing seen custom commands, target alias maps, byproducts-for-clean lists, and cached dependency closures.
  - `CustomCommandOutputs` and `AssumedSourceDependencies`: track output ownership and unresolved source assumptions.
  - `NinjaCommand`, `NinjaVersion`, `NinjaExpectedEncoding`, and many `NinjaSupports*` flags: external tool discovery results that gate generation behavior.
  - `TargetAliases`, `DefaultTargetAliases`, `PerConfigUtilityTargets`, `ByproductsForCleanTarget`, `CrossConfigs`, and `DefaultConfigs`: aliasing, clean, and multi-config integration state.

## Control flow
1. Construction sets Ninja-specific global state, including `FindMakeProgramFile = "CMakeNinjaFindMake.cmake"`, marks the CMake state as Ninja-oriented, and on Windows records `COMSPEC`.
2. `FindMakeProgram()` runs before generation to resolve the Ninja executable and version. Its success is a prerequisite for all later feature-gated behavior.
3. `CheckNinjaFeatures()` translates the detected version into capability flags. This is not cosmetic: later code uses these booleans to decide whether to emit console pools, implicit outputs, multiline depfiles, dyndep support, restat tooling, and code-page behavior.
4. `Generate()` starts by rejecting Ninja versions older than the hard minimum (`1.3`). It then initializes any output-path prefixing, opens build and rules streams, resets per-config dependency-closure caches, initializes top-level output names, and clears diagnostic scratch state.
5. `Generate()` delegates to `cmGlobalGenerator::Generate()`. That inherited phase drives local generators and target-level emission; this file then performs the global post-pass.
6. After the base pass returns, `Generate()` emits assumed source dependencies, target aliases, folder targets, and built-in targets into the common Ninja stream. If any prior error was recorded, it marks all relevant streams failed.
7. Stream shutdown occurs through `CloseCompileCommandsStream()`, `CloseRulesFileStream()`, and `CloseBuildFileStreams()`.
8. On supported platforms and tool versions, `CleanMetaData()` runs Ninja maintenance tools. `recompact` is skipped for multi-config manifests and missing `build.ninja`; `restat` is batched to stay below conservative Windows command-length limits.
9. Custom-command and file emission paths are incremental:
  - `AddCustomCommandRule()` ensures the generic `CUSTOM_COMMAND` rule exists.
  - `WriteCustomCommandBuild()` converts CMake command metadata into a `cmNinjaBuild`.
  - `WriteBuild()` serializes outputs, explicit dependencies, implicit dependencies, order-only dependencies, and variable bindings, optionally switching to an rspfile path when the line would exceed limits.
10. Language enablement passes through `EnableLanguage()`, which resolves compilers and, on Windows, marks the generator as “GCC on Windows” when the compiler metadata indicates GNU-style path semantics.
11. Build execution later uses `GenerateBuildCommand()` to return the exact Ninja command lines for one or more requested targets.

## Dependencies
- CMake core generator infrastructure: `cmGlobalCommonGenerator`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmLocalNinjaGenerator`, `cmGeneratorTarget`, `cmMakefile`, `cmState`, `cmStateDirectory`, `cmStateSnapshot`, `cmTarget`, and `cmTargetDepend`.
- File and output infrastructure: `cmGeneratedFileStream`, `cmOutputConverter`, `cmLinkLineComputer`, `cmNinjaLinkLineComputer`.
- Language and dependency helpers: `cmCxxModuleMapper`, `cmDyndepCollation`, `cmFortranParser`, `cmScanDepFormat`, `cmCxxModuleExportInfo`.
- Diagnostics and process utilities: `cmDiagnostics`, `cmMessageType`, `cmInstrumentation`, `cmSystemTools`, `cmVersion`.
- Third-party and support libraries: JSON reader/writer, `cmsys` file and string utilities, and `cmext` / `cm` helpers.
- External runtime dependency: the installed Ninja executable. This file probes both `--version` and Windows-only `-t wincodepage`, and later invokes `-t recompact` / `-t restat`.

## Integration points
- The file is tightly coupled to `cmLocalNinjaGenerator`, which provides config names and directory context, and to inherited `cmGlobalGenerator` traversal that emits target- and directory-level graph content.
- Multi-config support is provided via the derived `cmGlobalNinjaMultiGenerator` declared in the header; this implementation already contains virtual hooks such as `GetImplFileStream`, `GetConfigFileStream`, `GetCommonFileStream`, `ConfigDirectory`, `BuildAlias`, and `AppendNinjaFileArgument` that the derived class overrides.
- CMake’s build entry path uses `GenerateBuildCommand()` when `cmake --build` or equivalent runtime operations target a Ninja-generated tree.
- Compile command generation integrates with CMake’s broader `compile_commands.json` feature through `AddCXXCompileCommand()` and `CompileCommandsStream`.
- Regeneration and manifest hygiene integrate with CMake’s “regenerate during build” mode and Ninja’s metadata tools; behavior changes depending on `GetRegenerateDuringBuild()`.
- Built-in targets emitted here, such as rebuild-manifest, clean, help, and instrumentation targets, become stable integration surfaces consumed by users and higher-level CMake workflows.

## Risks
- Version-sensitive behavior is pervasive. Incorrect Ninja version detection or stale feature assumptions can lead to emitted syntax that the installed Ninja cannot parse.
- Windows handling is subtle:
  - encoding support depends on `-t wincodepage`;
  - command-line length limits affect `restat` batching and rspfile selection;
  - path slash normalization differs for GCC-like frontends versus MSVC-style tools.
- `WriteBuild()` and `WriteRule()` only perform structural checks. Invalid higher-level dependency sets, duplicate outputs, or semantically bad command strings can still propagate into broken manifests.
- Metadata cleanup runs external commands after generation. If these tools fail, the generator escalates to fatal errors, so filesystem state and tool availability directly affect reliability.
- The file caches path conversions and dependency closures. Any mismatch between cache keys and actual context would create hard-to-debug stale behavior, especially in multi-config or cross-config cases.
- C++20 modules and Fortran dyndeps are gated by feature probes. Unsupported tool versions fail late from the user perspective because support is validated at generation time, not at initial generator selection.

## Test/build signals
- Hard minimum Ninja version signal: `Generate()` emits a fatal error if `NinjaVersion < 1.3`.
- Feature probes are explicit test signals:
  - `ninja --version`
  - Windows-only `ninja -t wincodepage`
  - metadata maintenance via `ninja -t recompact` and `ninja -t restat`
- Error and warning signals visible in this file include:
  - fatal errors for missing rule names, missing commands, or missing outputs in low-level writers;
  - fatal errors when the detected Ninja version lacks required C++20 module support;
  - warnings when code-page detection cannot determine the build-file encoding.
- Generated artifact signals include `build.ninja`, `CMakeFiles/rules.ninja`, optional compile commands output, and config-specific manifest files via virtual stream hooks.
- Response-file switching is an internal build signal: `WriteBuild()` reports usage through the `usedResponseFile` out-parameter and emits `RSP_FILE` bindings when command lines exceed the configured threshold.
