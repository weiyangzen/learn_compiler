# Research: sources/cmake/Source/cmFileTimeCache.h

## Purpose
`cmFileTimeCache` declares a timestamp memoization helper for repeated file modification checks.

## Important APIs/Data Structures
- Public API: `Load`, `Remove`, `Compare`, and `DifferS`.
- Internal storage is `std::unordered_map<std::string, cmFileTime> Cache`.
- The interface is non-copyable, which matches its mutable cache ownership role.

## Control Flow
The API shape suggests a read-through cache: consumers ask for individual timestamps or pairwise comparisons, and the class decides whether to hit the filesystem or reuse stored values.

## Dependencies
It depends directly on `cmFileTime` and standard string/unordered-map types.

## Integration Points
This cache is a utility dependency for file-copy/install code and any other path that needs repeated timestamp comparisons during one operation.

## Risks
Because cache invalidation is manual, the class is only safe when the caller understands the mutation model of the files it watches. The header also exposes no concurrency guarantees.

## Test/Build Signals
Tests should validate memoization, invalidation, and fallback semantics under missing files. Header build sensitivity is minimal.
