# Research: sources/cmake/Tests/RunCMake/ctest_submit/RunCMakeTest.cmake

## Purpose
Primary test driver for the `ctest_submit` RunCMake suite. It assembles per-case configuration, invokes `run_cmake`/`run_ctest` style helpers, and defines which scenarios are exercised in this folder.

## Important APIs/Data Structures
- CMake commands used here: include, set, function, run_ctest, endfunction, run_ctest_submit, run_ctest_submit_debug, run_ctest_CDashUploadFTP, run_ctest_submit_FailDrop, block, unset, endblock.
- Local helper functions: run_ctest_submit, run_ctest_submit_debug, run_ctest_CDashUploadFTP, run_ctest_submit_FailDrop.
- Registered cases include: BadArg, BadPARTS, BadFILES, RepeatRETURN_VALUE, PARTSCDashUpload, PARTSCDashUploadType, PARTSDone, CDashUploadPARTS, CDashUploadFILES, CDashUploadNone, CDashUploadMissingFile, CDashUploadRetry, CDashSubmitQuiet, CDashSubmitVerbose, FILESNoBuildId, CDashSubmitHeaders, CDashUploadHeaders, CDashUploadFTP, FailDrop-, http.

## Control Flow
- Includes the shared RunCMake/RunCTest harness at the top to import the execution helpers and comparison logic.
- Seeds case-scoped variables such as `CASE_*`, `CTEST_*`, or `RunCMake_*` knobs before each run when the suite needs custom setup.
- Executes the scenario list in source order, so later cases may rely on previous setup patterns but not on hidden control flow outside this file.
- Uses `block()` scopes to isolate temporary variable overrides for preset, environment, or platform-specific cases.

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
- Contains 30 explicit case invocations and 4 local helper function(s).
- Presence of paired `-stdout.txt`, `-stderr.txt`, `-result.txt`, or `-check.cmake` files in the same folder signals snapshot-style regression coverage.
