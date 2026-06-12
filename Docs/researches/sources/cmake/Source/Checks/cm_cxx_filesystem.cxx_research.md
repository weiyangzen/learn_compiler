# Research: sources/cmake/Source/Checks/cm_cxx_filesystem.cxx

## Purpose
Provides the semantic runtime probe for `std::filesystem`. It does not stop at compilation; it exercises normalization and path-manipulation behavior known to differ across buggy standard-library implementations.

## Important APIs/Data Structures
- The probe uses `std::filesystem::path`, `lexically_normal`, `weakly_canonical`, `lexically_relative`, and a few platform- or library-specific workarounds.
- The GLIBCXX branches probe copy-on-write string interactions and a constructor-selection bug involving `std::string_view`-like types.

## Control Flow
- The executable returns non-zero if any semantic check fails, which is why the outer script prefers `try_run` when possible.
- Windows-only branches verify UNC path normalization, drive-prefix normalization, and a couple of historically missing LWG fixes.
- GLIBCXX-specific branches probe library bugs that only show up after compilation, such as path/string lifetime issues or overload-resolution mistakes.

## Dependencies
- Depends on `<filesystem>` and, on some libstdc++ configurations, `<string_view>`.

## Integration Points
- Used by `cm_cxx_features.cmake` to decide whether `std::filesystem` is safe enough for the project to use, especially on older or vendor-patched standard libraries.

## Risks
- This file is intentionally full of implementation-specific knowledge, so it will need updates as library bugs are fixed or new regressions appear.
- Cross-compiling environments cannot always run it, so fallback compile-only probing is weaker than the preferred runtime check.

## Test/Build Signals
- Signal is the probe executable’s exit code under `try_run`; non-zero means “present but behaviorally broken” rather than just “won’t compile”.
