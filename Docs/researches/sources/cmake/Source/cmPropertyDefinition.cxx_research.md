# Research: sources/cmake/Source/cmPropertyDefinition.cxx

- Purpose: Implements storage and lookup of property metadata definitions.
- Important APIs/data structures: Constructor moves the description/chaining data into the instance; `DefineProperty` lazily creates the outer and per-scope maps; `GetPropertyDefinition` returns a stored definition pointer or `nullptr`.
- Control flow: `DefineProperty` inserts the property name bucket if absent, then only emplaces a scoped definition when that scope was not already present; lookups first find the property name, then the specific scope.
- Dependencies: Uses tuple/piecewise construction to avoid extra temporary objects in `std::map`.
- Integration points: Supports the higher-level property registry and documentation/help generation code paths.
- Risks: There is no overwrite path or warning on duplicate definitions, so later registrants may assume they replaced metadata when they did not.
- Test/build signals: Validation should focus on first-write-wins behavior, per-scope separation, and null lookup for unknown scope/name combinations.
