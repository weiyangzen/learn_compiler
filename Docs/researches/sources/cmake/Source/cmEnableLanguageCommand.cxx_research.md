# Research: sources/cmake/Source/cmEnableLanguageCommand.cxx

## Purpose
Implements the `enable_language()` command, including policy-sensitive enforcement that `project()` should or must precede language enabling.

## Important APIs/Data Structures
- Entry point `cmEnableLanguageCommand(...)`.
- Uses `cmPolicies::CMP0165`, `cmDiagnostics::CMD_AUTHOR`, and `cmMakefile::EnableLanguage`.
- Parses an `OPTIONAL` keyword and collects remaining arguments as language names.

## Control Flow
The command first rejects empty argument lists. It then checks whether `PROJECT_NAME` is defined and interprets policy `CMP0165`: warn, ignore, or emit a fatal error. After that it separates the `OPTIONAL` keyword from language names and delegates to `mf.EnableLanguage(languages, optional)`.

## Dependencies
Depends on diagnostics, execution status, makefile APIs, message types, policies, and `cmSystemTools` for global fatal-error signaling.

## Integration Points
This command is the script-level gateway into CMake's compiler/language enablement machinery. Its policy handling integrates command behavior with the project's policy state.

## Risks
Policy-sensitive behavior means the same script can warn or fail depending on policy mode. The parser treats every non-`OPTIONAL` token as a language name, so misspellings flow downstream into `EnableLanguage`.

## Test/Build Signals
Tests should cover the three policy modes, `OPTIONAL` handling, empty arguments, and successful delegation to language enablement.
