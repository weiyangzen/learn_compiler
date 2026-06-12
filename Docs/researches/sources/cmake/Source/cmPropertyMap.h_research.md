# Research: sources/cmake/Source/cmPropertyMap.h

- Purpose: Declares a mutable map from property names to string values with helper APIs for list-like append and sorted enumeration.
- Important APIs/data structures: `cmPropertyMap` wraps `std::unordered_map<std::string, std::string>` and exposes `Clear`, `SetProperty`, `AppendProperty`, `GetPropertyValue`, `RemoveProperty`, `GetKeys`, and `GetList`.
- Control flow: Callers mutate property values by set/append/remove and query them either individually or as sorted snapshots for iteration/reporting.
- Dependencies: Uses `cmValue` to represent nullable values at the API boundary.
- Integration points: General-purpose backing store for object/property containers across CMake internals.
- Risks: `AppendProperty` treats non-string mode as semicolon-list concatenation, so callers must know whether the property is scalar or list-valued.
- Test/build signals: Tests should cover null-removal behavior, semicolon insertion versus raw string concatenation, and deterministic sorted key/list output.
