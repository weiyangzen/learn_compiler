# Research: sources/cmake/Source/cmGhsMultiGpj.h

## Purpose
Defines the small utility type that names supported Green Hills MULTI GPJ project categories and exposes helpers for converting those categories into emitted file tags.

## Important APIs/data structures
- `enum Types`: `INTEGRITY_APPLICATION`, `LIBRARY`, `PROJECT`, `PROGRAM`, `REFERENCE`, `SUBPROJECT`, `CUSTOM_TARGET`.
- `static void WriteGpjTag(Types, std::ostream&)`
- `static char const* GetGpjTag(Types)`

## Control flow
The header contains only declarations and the enum definition. All runtime behavior lives in the corresponding implementation file.

## Dependencies
- `<iosfwd>` to forward-declare stream types.
- `cmConfigure.h` for project configuration.

## Integration points
Generator code uses this header as the central type definition for GPJ target classification. `cmGhsMultiTargetGenerator` stores a `GhsMultiGpj::Types` value per generated target and passes it through these helpers when writing files.

## Risks
- The enum values are positional and are used as indexes by the implementation's static lookup table, so new entries must be added carefully.
- Because this class is purely static, there is no runtime validation layer around invalid enum values.

## Test/build signals
Build signal is API consistency between enum declarations and implementation. Functional verification is indirect through successful GPJ generation and correct tag selection for each target type.
