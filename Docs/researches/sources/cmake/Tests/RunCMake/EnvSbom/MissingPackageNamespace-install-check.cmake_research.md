# Research: sources/cmake/Tests/RunCMake/EnvSbom/MissingPackageNamespace-install-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for SBOM generation controlled through environment-driven export/install behavior. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Key CMake commands: `file`, `include`.
- Embedded file/fixture references: `/lib/sbom/test_project/test_targets.s`, `/../Sbom/MissingPackageNamespace-install-check.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/MissingPackageNamespace-install-check.cmake`.
- Touches sibling fixtures or expected-output files: `/lib/sbom/test_project/test_targets.s`, `/../Sbom/MissingPackageNamespace-install-check.cmake`.
- Depends on suite-level command patterns such as `include`, `project`, `file`, `set`, `run_cmake_install`, `list`.

## Integration Points
- Lives under the `EnvSbom` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/lib/sbom/test_project/test_targets.s, /../Sbom/MissingPackageNamespace-install-check.cmake) show which generated or source artifacts the test expects to exist.
