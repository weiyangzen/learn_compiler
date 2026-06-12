# Research: sources/cmake/Source/cmVSSolution.h

## Purpose
Defines the in-memory model for a Visual Studio solution, including projects, folders, per-configuration mappings, and solution-level properties.

## Important APIs/Data Structures
The central type is `cm::VS::Solution`, with nested `ProjectConfig`, `Project`, `Folder`, and `PropertyGroup`. It stores optional `VSVersion` and `VSExpress` metadata, global platform/configuration lists, top-level folders/projects/property groups, and private ownership maps keyed by `cm::string_view`. It also declares `WriteSln` and `WriteSlnx`.

## Control Flow
The public non-const methods imply a construction workflow: populate or retrieve named entities, fill configuration and dependency fields, then canonicalize order and serialize. The class is moveable but not copyable because it owns graph nodes through `std::unique_ptr`.

## Dependencies
Includes standard containers, `cm::optional`, `cm::string_view`, and `cmVSVersion.h`.

## Integration Points
Generators can treat this as a neutral intermediate representation for Visual Studio solutions, decoupling solution construction from the final `.sln` or `.slnx` writer.

## Risks
Many relationships are represented as raw pointers into owned node maps, which is efficient but requires the ownership maps to stay stable and the solution object not to outlive any serialized references. The string-view map keys also rely on the owned `Name` strings never moving independently of their containing node.

## Test/Build Signals
The header defines a rich structural contract, so compile-time drift will be caught widely. Runtime tests should validate pointer stability, canonical ordering, and correct serialization expectations against this model.
