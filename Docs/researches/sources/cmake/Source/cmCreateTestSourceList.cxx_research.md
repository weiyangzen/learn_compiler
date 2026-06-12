# Research: sources/cmake/Source/cmCreateTestSourceList.cxx

## Purpose
Implements the `create_test_sourcelist` helper that generates a test-driver source file and a semicolon-separated source list variable. It converts a list of test source files into a driver program based on CMake's `TestDriver.cxx.in` template.

## Important APIs/Data Structures
The main API is `cmCreateTestSourceList(std::vector<std::string> const&, cmExecutionStatus&)`. Important local data are the parsed `tests` vector, `tests_func_name` normalized identifiers, and generated strings for forward declarations and function-table entries.

## Control Flow
The function validates minimum arity, peels out optional `EXTRA_INCLUDE` and `FUNCTION` directives, then treats the remaining arguments as output variable name, driver filename, and test sources. It derives unique C identifiers from test paths, fills template definitions on `cmMakefile`, configures the driver file from `Templates/TestDriver.cxx.in`, marks the generated and input sources non-abstract, and stores the final source-list variable.

## Dependencies
Relies on `cmExecutionStatus`, `cmMakefile`, `cmSourceFile`, `cmSystemTools`, and string helpers such as `cmStrCat` and `MakeCidentifier`. Template expansion is delegated to `cmMakefile::ConfigureFile`.

## Integration Points
Used by the CMake command that creates test-driver source lists for `add_test`-style harnesses. It bridges user-facing listfile arguments to generated source files and source-file properties in the active makefile.

## Risks
Function-name derivation can collide for different file paths that normalize to the same C identifier, and the code only suppresses duplicate forward declarations rather than duplicate dispatch entries. The logic also assumes callers provide a driver filename with an extension and that the template path exists under the active CMake installation root.

## Test/Build Signals
The file emits direct argument-validation errors, so command tests can lock down edge cases like missing `FUNCTION` operands or extension-less driver names. Successful builds depend on the configured test-driver template and on generated declarations matching the actual test entry-point signatures.
