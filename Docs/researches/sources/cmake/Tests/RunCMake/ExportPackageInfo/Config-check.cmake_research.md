# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/Config-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `file`, `if`, `foreach`, `expect_object`, `endforeach`, `else`, `endif`.
- Important state variables: `out_dir`, `config`.
- Embedded file/fixture references: `/Assertions.cmake`, `/cps/foo/foo.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`.
- Touches sibling fixtures or expected-output files: `/Assertions.cmake`, `/cps/foo/foo.c`.
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExportPackageInfo/Config.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/EmptyConfig-check.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/EmptyConfig.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/Assertions.cmake, /cps/foo/foo.c) show which generated or source artifacts the test expects to exist.
