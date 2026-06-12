# Research: sources/cmake/Source/cmXCOFF.h

## Purpose
Declares the public AIX XCOFF parser/editing wrapper used to inspect and rewrite binary `LIBPATH` metadata.

## Important APIs/Data Structures
- `enum class Mode { ReadOnly, ReadWrite }` controls whether mutation APIs may succeed.
- Constructor `cmXCOFF(char const* fname, Mode = Mode::ReadOnly)` binds the wrapper to a file.
- Public methods are `GetErrorMessage`, boolean conversion, `GetLibPath`, `SetLibPath`, and `RemoveLibPath`.
- The implementation is hidden behind `std::unique_ptr<cmXCOFFInternal>`.

## Control Flow
The interface enforces a validity gate through `operator bool()` and the private `Valid()` helper. Mutation calls are contractually limited to instances created in `ReadWrite` mode.

## Dependencies
- `cm::optional` and `cm::string_view` for the public API.
- A compile-time guard requiring `CMake_USE_XCOFF_PARSER`.
- Forward declaration of `cmXCOFFInternal`.

## Integration Points
Higher-level code can treat this as a small object-format adapter: open a file, check validity, inspect `LIBPATH`, and optionally rewrite it.

## Risks
The header is platform-conditional but otherwise looks generic, so misuse on non-AIX or without the parser feature enabled is prevented only by compile-time guards. Returned `string_view` values are tied to internal storage lifetime.

## Test/Build Signals
Compile-time coverage depends on the feature macro being set only where the implementation is available. API tests should validate validity checks, read-only versus read-write behavior, and error-message reporting.
