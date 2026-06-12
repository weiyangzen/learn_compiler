# Research: sources/cmake/Source/Checks/cm_cxx17_check.cpp

## Purpose
Supplies the compile-only C++17 construct probe used by the companion configure-time check.

## Important APIs/Data Structures
- The source exercises `std::optional`, `std::size`, `std::invoke_result`, `std::unique_ptr::get`, and some platform-specific library interactions.
- The `_MSC_VER` branch adds COM smart-pointer construction to catch a known Windows/clang-cl/MSVC-family edge case.

## Control Flow
- The helper template `get_ptr` forces `std::invoke_result` instantiation around `T::get`.
- The `main` function compiles and type-checks the selected C++17 constructs, including the Windows-only branch when relevant, before returning a value that depends on those constructs.

## Dependencies
- Depends on `<optional>`, `<unordered_map>`, `<iterator>`, `<memory>`, and `<comdef.h>` on MSVC-family builds.

## Integration Points
- Used exclusively by `cm_cxx17_check.cmake` under `try_compile`.

## Risks
- This probe is intentionally targeted: it is designed to catch specific compiler/library bugs CMake has encountered, not to certify complete C++17 correctness.
- Platform-conditional code means different toolchains exercise different subsets.

## Test/Build Signals
- Signal is compile success in the configure-time probe, especially on historically troublesome compiler/library combinations.
