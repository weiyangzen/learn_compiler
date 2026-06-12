# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWPackage.h

## Purpose
Declares the IFW package metadata model used for root, component, and component-group packages.

## Important APIs/Data Structures
- `CompareTypes`, `CompareStruct`, and `DependenceStruct` encode version-comparison rules for IFW dependencies.
- Public fields mirror package XML content: translated names/descriptions, version, licenses, UI files, translations, selection behavior, replacement rules, privilege needs, and checkability.
- Main methods cover configuration from root options, components, groups, and common option prefixes, plus `GeneratePackageFile()`.
- Links to `Installer`, resolved dependency package pointers, and unresolved dependency records.

## Control Flow
The header shows a two-stage model: configure mutable fields from CPack state, then emit package XML later. The multiple `ConfigureFrom...` entry points explain why the implementation can be used for root packages and component-derived packages.

## Dependencies
Inherits from `cmCPackIFWCommon`; forward-declares `cmCPackComponent`, `cmCPackComponentGroup`, and `cmCPackIFWInstaller`.

## Integration Points
`cmCPackIFWGenerator` populates these objects and retains them in maps keyed by IFW package name. `cmCPackIFWInstaller` later drives serialization using the stored `Installer` pointer and `Directory`.

## Risks
This class mixes configuration state and dependency graph edges. Because most fields are plain strings/lists, invalid combinations are easy to represent and only partially validated later.

## Test/Build Signals
Header changes will ripple across all IFW package-generation code. Build success alone does not validate dependency or XML semantics; generated package metadata must be exercised in packaging tests.
