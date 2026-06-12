# Research: sources/cmake/Tests/CMakeLib/run_compile_commands.cxx

## Purpose
Standalone helper that parses `compile_commands.json` and re-executes each recorded compile command from its declared working directory.

## Important APIs/Data Structures
- `CompileCommandParser` with nested `CommandType` and `TranslationUnitsType`.
- Parser methods: `Parse`, `ParseTranslationUnits`, `ParseTranslationUnit`, `ParseString`, `Expect`, `ExpectOrDie`.
- `cmSystemTools::ParseUnixCommandLine` and `cmSystemTools::RunSingleCommand`.

## Control Flow
- Opens `compile_commands.json` in the current directory.
- Uses a lightweight handwritten JSON parser specialized for an array of objects with string key/value pairs.
- Iterates parsed translation units, tokenizes each `command` field, and reruns it inside the `directory` field.
- Emits `ERROR:` messages and exits on malformed JSON or failed command execution.

## Dependencies
- Uses `cmsys::ifstream` for file IO.
- Uses `cmSystemTools` for command-line tokenization and process execution.

## Integration Points
- Built only when `TEST_CompileCommandOutput` is enabled.
- Validates that generated compile command databases are both syntactically acceptable to this parser and executable in practice.

## Risks
- The parser is intentionally narrow and does not support general JSON features beyond what the tool expects.
- It assumes the `command` field is a Unix-style shell string rather than a `arguments` array.

## Test/Build Signals
- Built as `runcompilecommands`, not part of the aggregated `CMakeLibTests` launcher.
- Exit code and explicit `ERROR:` diagnostics make it suitable for automation wrappers.
