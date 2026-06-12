# Research: sources/cmake/Tests/Properties/SubDir2/CMakeLists.txt

## Purpose
Configures the `SubDir2` test scope and declares build targets such as `subdirtest`, `set_prop_lib_1`, `set_prop_lib_2`, `set_prop_lib_3` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `subdirtest` (executable), `set_prop_lib_1` (library), `set_prop_lib_2` (library), `set_prop_lib_3` (library)
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `set_source_files_properties`, `add_executable`, `add_library`, `foreach`, `generate_file_for_set_property_test`, `endforeach`, `target_sources`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
