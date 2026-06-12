# Research: sources/cmake/Source/cmTestGenerator.cxx

## Purpose
Generates CMake script fragments that recreate configured tests in the generated test metadata, handling generator expressions, configuration-aware tests, launchers, emulators, and policy-sensitive quoting.

## Important APIs/Data Structures
`cmTestGenerator` derives from `cmScriptGenerator`. Key helpers are `needToQuoteTestName`, `TestName`, `GenerateCommand`, `GenerateScriptForConfig`, `GenerateOldStyle`, `GenerateBacktrace`, and `EvaluateCommandLineArguments`. It works from a `cmTest*` plus a `cmLocalGenerator*`.

## Control Flow
Construction chooses whether actions are generated per configuration based on whether the test is old-style. `GenerateScriptActions` delegates either to per-config generation or `GenerateOldStyle`. `GenerateCommand` expands generator expressions, optionally expands list arguments, resolves executable targets to built paths, prepends `TEST_LAUNCHER` and sometimes `CROSSCOMPILING_EMULATOR`, then quotes the final command line. `GenerateScriptForConfig` emits `add_test(...)` and `set_tests_properties(...)` with evaluated property values and a `_BACKTRACE_TRIPLES` payload. `NeedsScriptNoConfig` decides whether a fallback `NOT_AVAILABLE` stanza is required for config-dependent commands in multi-config contexts.

## Dependencies
Depends on `cmGeneratorExpression`, `cmGeneratorTarget`, `cmLocalGenerator`, `cmMakefile`, `cmScriptGenerator`, `cmSystemTools`, `cmPolicies`, and `cmTest`.

## Integration Points
Consumes `cmTest` objects produced at configure time and emits the generated test script consumed by CTest. It also reads executable target properties such as `TEST_LAUNCHER` and `CROSSCOMPILING_EMULATOR`.

## Risks
Behavior varies with policies `CMP0110`, `CMP0158`, and `CMP0178`, so quoting and launcher/emulator handling are compatibility-sensitive. Generator-expression evaluation occurs both in commands and properties; mistakes can produce wrong command lines or silently drop empty arguments under old policy modes.

## Test/Build Signals
Important tests include executable-target substitution, launcher/emulator prepending, name quoting, `COMMAND_EXPAND_LISTS`, old-style generation, and multi-config fallback generation. The emitted backtrace triples are also a useful verification point.
