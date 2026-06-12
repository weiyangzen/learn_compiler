# Research: sources/cmake/Source/cmInstalledFile.cxx

## Purpose
Implements storage for install-file metadata where filenames and properties are preserved as compiled generator expressions rather than immediately evaluated strings.

## Important APIs/Data Structures
- `SetName(cmMakefile*, std::string const&)` parses and stores the install file name as a `cmCompiledGeneratorExpression`.
- `SetProperty`, `AppendProperty`, and `RemoveProperty` manage a `PropertyMapType` whose values hold vectors of compiled expressions.
- `GetProperty(...)`, `GetPropertyAsBool(...)`, and `GetPropertyAsList(...)` expose raw property text in concatenated, boolean, or list form.

## Control Flow
Every setter creates a `cmGeneratorExpression` with the current makefile backtrace and stores compiled expressions rather than evaluated values. `SetProperty` clears an existing property first, while `AppendProperty` accumulates expressions. Reads are intentionally shallow: `GetProperty` concatenates the original expression input strings with `;`, and list/bool helpers reinterpret that combined text.

## Dependencies
Depends on `cmGeneratorExpression`, `cmMakefile`, `cmList`, `cmListFileCache`, and `cmValue`.

## Integration Points
This type is a metadata carrier for install rules that need to preserve genex-aware properties until a later evaluation phase.

## Risks
The getters return original expression text, not evaluated results, so downstream code must know when evaluation is still pending. `GetNameExpression` assumes `SetName` was called first.

## Test/Build Signals
Good signals are multiple appended property expressions, boolean/list reinterpretation of stored text, and backtrace-sensitive generator-expression compilation.
