# Research: sources/cmake/Tests/RunCMake/GenEx-LINK_GROUP/RunCMakeTest.cmake

## Purpose
- Acts as the RunCMake harness entrypoint for this test directory, enumerating named `run_cmake(...)` cases and therefore defining the scenario matrix exercised by CMake's test driver.

## Important APIs/Data Structures
- Primary CMake commands: `include()`.
- Additional commands/macros observed: `run_cmake()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- The harness dispatches each named case to the shared `RunCMake` infrastructure, which configures the matching `<case>.cmake` file and compares emitted output against sibling expectation files.
- Custom commands/targets turn generator-expression evaluation into observable build-time output so the fixture can assert expansion results beyond plain configure diagnostics.

## Dependencies
- Depends on the shared `RunCMake` test module provided by the CMake test suite.

## Integration Points
- Integrates with the `GenEx-LINK_GROUP` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Build/test signal comes from executing named cases: `add_custom_target`, `add_custom_command`, `add_link_options`, `link_directories`, `target_link_options`, `target_link_directories`, `invalid-property`, `no-arguments`, `empty-arguments`, `forbidden-arguments`, `nested-incompatible-genex`, `invalid-feature`, ....
