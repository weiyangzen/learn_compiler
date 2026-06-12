# Research: sources/cmake/Source/cmProperty.h

- Purpose: Declares the shared enumeration of CMake property scopes.
- Important APIs/data structures: `cmProperty::ScopeType` enumerates `TARGET`, `SOURCE_FILE`, `DIRECTORY`, `GLOBAL`, `CACHE`, `TEST`, `VARIABLE`, `CACHED_VARIABLE`, `INSTALL`, and `FILE_SET`.
- Control flow: There is no runtime behavior; the enum is a type-level contract for property definition and lookup code.
- Dependencies: No external dependencies beyond the configure header.
- Integration points: Used by property metadata registries and any code that distinguishes property scope when defining, querying, or documenting properties.
- Risks: Enum ordering becomes an implicit ABI/shared contract for maps and switch statements elsewhere, so adding/reordering values needs broad coordination.
- Test/build signals: Coverage is indirect through property-definition and property-query paths that rely on these scope tags.
