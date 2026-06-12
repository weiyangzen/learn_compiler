# Research: sources/cmake/Source/cmFileSetMetadata.h

## Purpose
`cmFileSetMetadata.h` declares the enums, descriptors, and query helpers that define what a file-set type means inside CMake.

## Important APIs/Data Structures
- Visibility model: `Visibility` plus conversion and predicate helpers.
- Lookup model: `FileSetLookup` distinguishes target-local versus dependency-inclusive search behavior.
- Dependency model: `DependencyMode`, `DependencySet`, and the `FileSetDescriptor` fields `SupportedDependencies` and `DefaultDependency`.
- Attribute model: `FileSetAttributes` and `AttributeSet`.
- Public registry helpers expose descriptor lookup, dependency/attribute queries, known types, and name validation.

## Control Flow
The header encodes design constraints more than executable flow. The main declared rule is that `DependencyMode` ordering matters because `std::set` order is used to choose fallback modes in the implementation.

## Dependencies
It depends on `cm::optional`, `cm::string_view`, and `cmext::enum_set`, and forward-declares `cmMakefile`.

## Integration Points
This metadata layer is the companion to `cmFileSet`; it provides the canonical constants and semantic lookup functions that other target and generator code can rely on when reasoning about file-set behavior.

## Risks
The descriptor contract is easy to misuse if new types are added without carefully selecting lookup mode, dependency support, and attributes. Because the header exposes several enums and constexpr-like constants, compatibility pressure is high once external code depends on them.

## Test/Build Signals
Header build risk is moderate because it defines a shared semantic contract used across multiple subsystems. Tests should lock down enum ordering assumptions, descriptor completeness, and public known-type exposure.
