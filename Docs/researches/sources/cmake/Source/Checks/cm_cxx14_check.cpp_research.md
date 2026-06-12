# Research: sources/cmake/Source/Checks/cm_cxx14_check.cpp

## Purpose
Supplies the compile-only C++14 construct probe used by the companion CMake check script.

## Important APIs/Data Structures
- The source exercises `std::cbegin`, `std::cend`, and `std::unique_ptr` construction/use.
- The `main` return expression forces the compiler to instantiate and type-check the selected features rather than optimizing them away at parse time.

## Control Flow
- If the compiler and standard library can compile these constructs in C++14 mode, the probe passes; otherwise the outer script marks C++14 support broken for CMake’s needs.

## Dependencies
- Depends on `<iterator>`, `<memory>`, and the compiler’s C++14 library mode.

## Integration Points
- Used only by `cm_cxx14_check.cmake` in a `try_compile` context.

## Risks
- This probe intentionally samples only the constructs that matter to the build; it does not prove complete C++14 conformance.
- A compiler can accept the syntax but still fail elsewhere in the full project.

## Test/Build Signals
- Signal is purely compile success or failure inside the configure-time check.
