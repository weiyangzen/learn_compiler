# Research: sources/cmake/Tests/InstallMode/subpro_b_shared_lib/include/shared_lib.h

File profile: C or C++ header fixture; 5 lines / 85 characters.
Suite context: `InstallMode`. Install-mode propagation and symlink/copy semantics coverage.

## Purpose
This header supports the `InstallMode` test fixture and exposes symbols such as `shared_hello`. It exists so dependent translation units can model a specific include, interface, or linkage scenario.

## Important APIs/Data Structures
Included headers: `shared_lib_export.h` Notable functions/macros in use: `shared_hello`

## Control Flow
The header contributes declarations and compile-time structure; execution order is determined by the translation units that include it.

## Dependencies
Direct dependencies are the included headers `shared_lib_export.h` plus the build-system target relationships established by the surrounding test.

## Integration Points
`sources/cmake/Tests/InstallMode/subpro_b_shared_lib/include/shared_lib.h` integrates as a fixture source within the `InstallMode` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Symlink-versus-copy assertions are platform- and filesystem-sensitive, especially on Windows and restricted CI runners.

## Test/Build Signals
The file primarily contributes fixture data, so its signal is whether the enclosing `InstallMode` test consumes it successfully.
