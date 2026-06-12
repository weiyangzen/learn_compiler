# Research: sources/cmake/Source/cmCustomCommandGenerator.cxx

## Purpose
Transforms a declarative `cmCustomCommand` into a generator-ready command description for a specific configuration. It resolves generator expressions, executable-target substitutions, cross-compiling emulators, escaped command strings, and depfile paths.

## Important APIs/Data Structures
Key helpers are `EvaluateSplitConfigGenex`, `EvaluateDepends`, `EvaluateOutputs`, `EvaluateDepfile`, and `EvaluateComment`. The main class APIs are the constructor, `GetCommand`, `AppendArguments`, `GetDepfile`, `GetInternalDepfile`, `GetComment`, and accessors for outputs, byproducts, dependencies, utilities, and configs.

## Control Flow
Construction parses every command-line argument with config-aware generator-expression evaluation, records referenced utility targets, optionally appends a `cmake_transform_depfile` post-step, expands outputs and dependencies, resolves the working directory, and precomputes emulator arguments for cross-compiling executable targets. Later queries either return cached vectors or synthesize an escaped shell command from the pre-expanded argv plus emulator and target-location substitutions.

## Dependencies
Depends on `cmCustomCommand`, `cmGeneratorExpression`, `cmLocalGenerator`, `cmGeneratorTarget`, `cmGlobalGenerator`, `cmCryptoHash`, `cmTransformDepfile`, `cmSystemTools`, and CMake list/string utilities. It also uses depfile-format information from the global generator.

## Integration Points
Every backend that needs concrete custom-command invocations uses this class as the bridge from listfile semantics to emitted build rules. It is especially important for Ninja/MSBuild depfile handling and for cross-config or cross-compiling command evaluation.

## Risks
The config-splitting logic for `$<COMMAND_CONFIG:...>` and `$<OUTPUT_CONFIG:...>` is subtle; mistakes can create wrong-path dependencies or target references only in multi-config builds. Shell escaping is also generator-sensitive, so regressions often appear only on specific platforms or when list expansion and emulators interact.

## Test/Build Signals
The implementation exposes many branchable behaviors that generator tests can observe: target-name substitution, depfile transformation, path normalization, and cross-compiling emulator injection. Use of `cmCryptoHash` for internal depfile naming provides a stable build artifact contract worth locking down in tests.
