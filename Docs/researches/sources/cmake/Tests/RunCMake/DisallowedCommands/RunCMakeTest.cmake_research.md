# Research: sources/cmake/Tests/RunCMake/DisallowedCommands/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake policy suite checking that commands forbidden by newer policies fail with the expected diagnostics. Representative cases: ${p}-NEW.

## Important APIs/Data Structures
- Key CMake commands: `include`, `foreach`, `run_cmake`, `endforeach`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Iteration is used to fan the same assertion pattern across multiple variants. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `include`, `subdir_depends`, `use_mangled_mesa`, `load_command`, `output_required_files`, `export_library_dependencies`.

## Integration Points
- Lives under the `DisallowedCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The file is exercised directly by the `RunCMake` harness during configure-time testing.
