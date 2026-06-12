# Research: sources/cmake/Source/cmPropertyDefinition.h

- Purpose: Declares metadata containers for documented CMake properties and a map keyed by property name plus scope.
- Important APIs/data structures: `cmPropertyDefinition` stores short/full descriptions, `Chained`, and `InitializeFromVariable`; `cmPropertyDefinitionMap` stores `std::map<std::string, ScopeMap>` and exposes `DefineProperty`, `GetPropertyDefinition`, and `GetMap`.
- Control flow: Callers register property metadata once and later query it by name/scope to drive help output or initialization logic.
- Dependencies: Depends on `cmProperty::ScopeType` plus standard map/string types.
- Integration points: Part of the property-definition subsystem that documents known properties and whether they chain/inherit.
- Risks: The map API does not update existing definitions, so duplicate registration silently keeps the first definition.
- Test/build signals: Tests should verify scope-sensitive lookup and that repeated definitions do not overwrite prior metadata.
