# Research: sources/ccache/src/third_party/fmt/CMakeLists.txt

## Purpose
This CMake file registers the bundled fmt dependency and builds a local static library target, `dep_fmt`, from the library’s compiled source entry point.

## Important APIs/Data Structures
- `register_dependency(Fmt BUNDLED 12.0.0)`: declares the dependency identity and bundled version.
- `add_library(dep_fmt STATIC fmt/format.cc)`: builds fmt as a static library from a single translation unit.
- `target_include_directories(dep_fmt SYSTEM PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")`: exports the current source tree as a system include path.
- `target_link_libraries(dep_fmt PRIVATE standard_settings)`: binds the target to project-local compile/link settings.

## Control Flow
The file has a straight-line build definition:
1. Register dependency metadata.
2. Create the static library.
3. Publish include directories.
4. Attach shared build settings.

There are no conditionals, options, or install/export rules here.

## Dependencies
- Depends on a project-specific `register_dependency` macro/function that is not defined in this file.
- Depends on a project-specific `standard_settings` target for compile flags or common configuration.
- Compiles `fmt/format.cc`, which in turn pulls in the library’s headers.

## Integration Points
- Other project targets can link `dep_fmt` to consume the bundled formatting library.
- `PUBLIC` include propagation allows downstream includes such as `fmt/base.h` and `fmt/core.h`.
- `SYSTEM` classification signals that warnings from fmt headers should be treated as third-party noise.

## Risks
- The file assumes `register_dependency` and `standard_settings` already exist in the parent build; misordering or missing definitions will fail configuration.
- Only `fmt/format.cc` is compiled, so any mismatch between header configuration macros and this translation unit can surface as link or ODR issues.
- There is no option here to switch between header-only and compiled fmt modes; the project has committed to the compiled library path for this bundle.

## Test/Build Signals
- Version signal is explicit: bundled fmt is declared as `12.0.0`.
- The presence of a compiled target rather than header-only usage suggests link-time validation is required in addition to compile-time header checks.
- No tests are declared here; verification must occur elsewhere in the build or test system.
