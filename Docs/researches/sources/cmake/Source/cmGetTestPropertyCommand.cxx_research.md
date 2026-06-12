# Research: sources/cmake/Source/cmGetTestPropertyCommand.cxx

## Purpose
Implements the `get_test_property()` command handler for CMake script execution. The function resolves an optional `DIRECTORY` scope, locates a named test in the selected `cmMakefile`, reads one property from that test, and writes the result into a CMake variable in the caller's active makefile scope.

## Important APIs/data structures
- `bool cmGetTestPropertyCommand(std::vector<std::string> const&, cmExecutionStatus&)`: the command entry point.
- `cmExecutionStatus`: supplies the current `cmMakefile` and error reporting via `SetError`.
- `SetPropertyCommand::HandleAndValidateTestDirectoryScopes(...)`: validates the optional `DIRECTORY` argument and returns the makefile that owns the target test scope.
- `cmMakefile::GetTest(...)`: resolves the `cmTest` instance by name.
- `cmTest::GetProperty(...)` and `cmMakefile::AddDefinition(...)`: read the property and publish the result back into CMake variable state.

## Control flow
The function first validates the argument count, accepting either the legacy 3-argument form or the 5-argument `DIRECTORY <dir>` form. It then resolves the effective test directory through `HandleAndValidateTestDirectoryScopes`, which can fail early on invalid scoping. Once the correct `cmMakefile` is selected, it looks up the named test, optionally reads the requested property if the property name is non-empty, and writes the value into the caller's makefile. If the test or property is missing, it sets the output variable to `NOTFOUND` rather than raising an error.

## Dependencies
- Local command framework: `cmExecutionStatus`, `cmMakefile`, `cmValue`.
- Test model: `cmTest`.
- Shared scope-validation logic from `cmSetPropertyCommand`.

## Integration points
This command participates in CMake's script/configure phase rather than generator output. Its scope handling is aligned with other `set/get ... property` commands through the shared `cmSetPropertyCommand` helper, which keeps directory semantics consistent across command families.

## Risks
- The caller-facing variable is always written into `status.GetMakefile()`, even when the test is read from another directory makefile. That is intentional but easy to misread during maintenance.
- An empty property name silently produces `NOTFOUND`; callers rely on that sentinel rather than diagnostics.
- Any future changes to directory-scope validation in `cmSetPropertyCommand` will directly alter this command's behavior.

## Test/build signals
The file is a configure-time command implementation with no build-step logic. Useful validation signals are argument-count failures, invalid `DIRECTORY` scope handling, successful cross-directory property lookup, and the `NOTFOUND` fallback for absent tests or properties.
