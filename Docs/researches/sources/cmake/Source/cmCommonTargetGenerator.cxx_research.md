# Research: sources/cmake/Source/cmCommonTargetGenerator.cxx

## Purpose
Implements shared per-target generation logic used by Makefile- and Ninja-like generators. It centralizes flag computation, include/define caching, Fortran-specific behavior, linked-target support-directory discovery, code-check launcher command construction, and linker/compiler launcher handling.

## Important APIs/Data Structures
- Construction wires together `cmGeneratorTarget`, `cmMakefile`, `cmLocalCommonGenerator`, `cmGlobalCommonGenerator`, and available configuration names.
- Cached query methods: `GetFlags`, `GetDefines`, `GetIncludes` using internal `Configs -> ByConfig -> ByLanguageMap`.
- Language helpers: `AppendFortranFormatFlags`, `AppendFortranPreprocessFlags`, `AppendOSXVerFlag`, `HaveRequiredLanguages`.
- Link/support helpers: `GetLinkedTargetDirectories`, `ComputeTargetCompilePDB`, `GetManifests`, `GetAIXExports`.
- Tooling helpers: `GetCompilerLauncher`, `GenerateCodeCheckRules`, `GetLinkerLauncher`.
- `LinkedTargetDirs` holds `Direct` and `Forward` support-directory lists.

## Control Flow
- `GetFlags`, `GetDefines`, and `GetIncludes` lazily compute per-config/per-language values once, cache them, and return copies for later rule generation.
- Fortran helpers inspect source properties first and fall back to target properties before appending compiler options from makefile definitions.
- `GetLinkedTargetDirectories` walks link information for a target, resolves synthetic dependencies when present, filters out imported/irrelevant/late-built targets, and accumulates support directories needed for C++20 module or Fortran module consumption. It separately tracks direct and forwarded directories while deduplicating both.
- `ComputeTargetCompilePDB` returns empty for unsupported target types, otherwise chooses an explicit target compile PDB path or synthesizes a Visual Studio-like default under the support directory.
- `GenerateCodeCheckRules` evaluates per-language properties such as `*_CLANG_TIDY`, `*_INCLUDE_WHAT_YOU_USE`, `*_CPPLINT`, `*_CPPCHECK`, `*_ICSTAT`, and `*_PVS_STUDIO`. If any are enabled, it builds a `cmake -E __run_co_compile` wrapper command, injects launcher handling, generator-specific clang-tidy export-fixes handling, and tool-specific required arguments before appending `--` to hand control back to the real compile command.
- `GetLinkerLauncher` evaluates a generator-expression-based linker launcher property, then converts the semicolon list into a properly shell-escaped command string.
- `HaveRequiredLanguages` validates that every source language is enabled in the global state and issues a fatal error otherwise.

## Dependencies
- Generation graph classes: `cmGeneratorTarget`, `cmLocalCommonGenerator`, `cmGlobalCommonGenerator`, `cmComputeLinkInformation`.
- Generator-expression infrastructure: `cmGeneratorExpression`, `cmGenExContext`, `cmGeneratorExpressionDAGChecker`.
- Source/target metadata: `cmSourceFile`, `cmStateTypes`, `cmMakefile`.
- Output formatting: `cmOutputConverter`, `cmSystemTools`, `cmList`, `cmRange`.

## Integration Points
- Shared base logic for concrete Makefile/Ninja target generators.
- Connects target properties and link analysis to emitted compile/link rules.
- Integrates with static analysis/co-compile tools by generating wrapper commands around the actual compiler invocation.
- Uses global generator services to track clang-tidy export-fixes directories/files and target ordering.

## Risks
- The code-check wrapper path is feature-dense and generator-specific; subtle quoting or path-conversion bugs can break builds only when specific analyzers are enabled.
- Synthetic dependency resolution inside `GetLinkedTargetDirectories` recursively traverses target maps and depends on consistent synthetic-dependency population upstream.
- Cached flags/defines/includes are keyed by config and sometimes architecture string; callers must use consistent keys or risk stale/misapplied values.
- Language-enabled validation issues fatal errors late in generation if earlier layers missed enabling a required language.

## Test/Build Signals
- Strong regression targets include Fortran format/preprocess property precedence, module-support directory propagation, compile PDB defaults, linker launcher evaluation, and code-check command emission for Make, Ninja, and FASTBuild generator names.
- Build signals are generator-facing: defects appear as broken compile/link command lines rather than local compile errors in this file.
