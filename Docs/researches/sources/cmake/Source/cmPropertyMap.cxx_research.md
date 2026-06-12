# Research: sources/cmake/Source/cmPropertyMap.cxx

- Purpose: Implements `cmPropertyMap` mutation and sorted snapshot behavior.
- Important APIs/data structures: `SetProperty` erases on null `cmValue`; `AppendProperty` conditionally inserts a `;`; `GetPropertyValue` wraps stored strings in `cmValue`; `GetKeys` and `GetList` copy and sort data from the unordered map.
- Control flow: Operations are straightforward map mutations; enumeration paths allocate vectors, reserve size, copy keys or key/value pairs, and sort them lexicographically by key before returning.
- Dependencies: Uses `<algorithm>` and standard containers only.
- Integration points: Serves as the concrete storage behind higher-level property-bearing objects.
- Risks: Sorting happens on every enumeration call, which is fine for small maps but can become a hidden cost if large property sets are repeatedly listed.
- Test/build signals: Unit tests should verify removal through null assignment, append semantics, and ordering guarantees from `GetKeys`/`GetList`.
