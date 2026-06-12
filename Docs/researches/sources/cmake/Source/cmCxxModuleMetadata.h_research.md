# Research: sources/cmake/Source/cmCxxModuleMetadata.h

## Purpose
Declares the C++ module metadata manifest model and the operations for loading, saving, and applying it to targets. It is the typed schema that the JSON implementation works against.

## Important APIs/Data Structures
The core structures are `PreprocessorDefineData`, `LocalArgumentsData`, `ModuleData`, `ParseResult`, and `SaveResult`. Public static APIs are `LoadFromFile`, `ToJsonValue`, `SaveToFile`, and the overloaded `PopulateTarget` helpers.

## Control Flow
Callers either parse a metadata file into a `cmCxxModuleMetadata` object or construct one programmatically, then apply it to one or more target configurations. Overloads of `PopulateTarget` provide single-config and default-config convenience entry points.

## Dependencies
Uses STL containers, `cm::optional`, `cm::string_view`, and JsonCpp's `Json::Value`. `cmTarget` is forward-declared to avoid dragging the full target model into every includer.

## Integration Points
The header is shared by metadata producers, consumers, and target-configuration code. It formalizes the JSON contract and how imported/local targets receive module-related properties.

## Risks
Because the schema is embedded in public structs, changes are invasive and must stay synchronized with the parser and serializer. Optional local-arguments data also means downstream code must handle sparse manifests carefully.

## Test/Build Signals
Compile-time breakage would catch field or API drift quickly. Functional correctness still depends on parser/serializer and target-population tests that exercise the declared schema.
