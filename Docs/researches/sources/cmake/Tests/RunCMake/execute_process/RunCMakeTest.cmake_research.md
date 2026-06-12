# Research: sources/cmake/Tests/RunCMake/execute_process/RunCMakeTest.cmake

## Purpose
Primary test driver for the `execute_process` RunCMake suite. It assembles per-case configuration, invokes `run_cmake`/`run_ctest` style helpers, and defines which scenarios are exercised in this folder.

## Important APIs/Data Structures
- CMake commands used here: include, run_cmake_with_options, set, run_cmake_command, unset, run_cmake, if, run_cmake_script, endif.
- No local helper functions are declared; the file relies directly on imported RunCMake/RunCTest helpers.
- Registered cases include: ConfigureErrorANY, MergeOutput, MergeOutputFile, MergeOutputVars, EncodingMissing, EncodingUnknown, EncodingCMP0176-NEW, EncodingCMP0176-OLD, EncodingAUTO, EncodingUTF-8, EncodingUTF8, Environment, EnvironmentModification, EnvironmentModificationError, ExitValues, EchoCommand, EchoCommand2, EchoCommand3, EchoVariable, CommandError.

## Control Flow
- Includes the shared RunCMake/RunCTest harness at the top to import the execution helpers and comparison logic.
- Seeds case-scoped variables such as `CASE_*`, `CTEST_*`, or `RunCMake_*` knobs before each run when the suite needs custom setup.
- Executes the scenario list in source order, so later cases may rely on previous setup patterns but not on hidden control flow outside this file.

## Dependencies
- Depends on the shared RunCMake infrastructure included at the top of the file.
- Consumes sibling `.cmake`, `.txt`, shell, or helper executable sources whose stems match the registered case names.

## Integration Points
- Serves as the entry point the top-level CMake test driver executes for this folder.
- Maps human-readable case names to the sibling expected-output fixtures that determine pass/fail behavior.

## Risks
- Case names are part of the output-file naming contract; renaming a case without renaming fixtures breaks comparison.
- This driver is sensitive to platform guards, environment variables, and helper executable availability because those gates change which subcases actually run.

## Test/Build Signals
- Contains 44 explicit case invocations and 0 local helper function(s).
- Presence of paired `-stdout.txt`, `-stderr.txt`, `-result.txt`, or `-check.cmake` files in the same folder signals snapshot-style regression coverage.
