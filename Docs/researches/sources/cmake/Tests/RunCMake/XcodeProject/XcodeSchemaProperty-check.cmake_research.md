# Research: sources/cmake/Tests/RunCMake/XcodeProject/XcodeSchemaProperty-check.cmake

## Purpose

This check script validates post-configure or post-build state for the `XcodeSchemaProperty-check.cmake` case. In the `RunCMake` layout it acts as the assertion layer that inspects generated files, build products, or Xcode project metadata after the main scenario has run, tying the case to `XcodeSchemaProperty.cmake`.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `function`, `set`, `file`, `string`, `if`, `endif`, `endfunction`, `return`, `list`, `check_property`. Important state is carried through variables such as `RunCMake_TEST_BINARY_DIR`, which the `RunCMake` harness or generator consumes when configuring and executing the case. The file defines helper functions `check_property`, `check_property_count`, `check_no_property`, `expect_schema`, `expect_no_schema` to factor repeated setup or assertions across related cases. The check logic is structurally paired with sibling scenario files such as `XcodeSchemaProperty.cmake`.

## Control Flow

Control flow is assertion-driven. The script imports any local helper modules it needs, inspects generated files or build artifacts in `RunCMake_TEST_BINARY_DIR`, and records failure by setting `RunCMake_TEST_FAILED` or by triggering a CMake error path when an expected attribute, file, or message is absent. The flow usually consists of a small number of deterministic checks rather than iterative build logic.

## Dependencies

The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/XcodeProject`, notably `XcodeSchemaProperty.cmake`.

## Integration Points

The file integrates into the CMake `XcodeProject` `RunCMake` regression suite rather than standing alone. It connects a generated build tree back to the harness by translating filesystem or project-file observations into pass/fail state. Related listed files in the same directory include `XcodeSchemaProperty.cmake`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

A passing signal is the absence of `RunCMake_TEST_FAILED` or explicit CMake error emission after the script inspects the generated tree. Failing signals are usually missing files, missing attributes, or unexpected text matches. Companion verification artifacts in the same directory include `XcodeSchemaProperty.cmake`.
