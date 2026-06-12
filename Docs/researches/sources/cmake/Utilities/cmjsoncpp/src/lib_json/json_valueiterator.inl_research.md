# Research: sources/cmake/Utilities/cmjsoncpp/src/lib_json/json_valueiterator.inl

## Purpose
This inline file implements the iterator types used by `Json::Value` containers. It provides shared behavior for mutable and const iteration over the internal `ObjectValues` map that backs both JSON objects and arrays.

## Important APIs/data structures
- `ValueIteratorBase` stores the underlying `Value::ObjectValues::iterator` plus an `isNull_` flag used for default/null iterators.
- Core methods include `deref`, `increment`, `decrement`, `computeDistance`, `isEqual`, `copy`, `key`, `index`, `name`, and `memberName`.
- `ValueConstIterator` and `ValueIterator` are thin wrappers over `ValueIteratorBase` with conversion/assignment behavior.
- Keys are surfaced through `Value::CZString`, which can represent either string object members or numeric array indices.

## Control flow
The iterators do not own container state; they forward directly into the underlying map iterator. `deref` returns `current_->second`. Navigation increments or decrements `current_`. Comparison special-cases default-constructed null iterators through `isNull_` because comparing two default `std::map::iterator` values is not portable.

Metadata access branches on whether the current key is string-backed or index-backed:
- `key()` returns a `Json::Value` wrapping either the member name or numeric index.
- `index()` returns the numeric array index when present, otherwise `UInt(-1)`.
- `name()` and `memberName()` expose object-member names as strings or C-string spans.

`ValueIterator` deliberately throws in the constructor that takes a `ValueConstIterator`, preventing const-to-mutable iterator conversion.

## Dependencies
- Included directly by `json_value.cpp`; it assumes the surrounding translation unit has already defined `Value`, `CZString`, and `throwRuntimeError`.
- Uses the internal `ObjectValues` map type and standard iterator semantics.

## Integration points
- `Value::begin()` and `Value::end()` in `json_value.cpp` construct these iterators for objects and arrays.
- Writer code and any consumer iterating through `Json::Value` containers indirectly exercise these methods.
- Object member enumeration and array traversal semantics depend on the key/index accessors implemented here.

## Risks
- `computeDistance` manually walks the iterator range because `std::distance` was avoided for portability. That makes distance computation linear and sensitive to iterator validity.
- The null-iterator workaround is subtle and exists specifically because default `std::map::iterator` comparison is not portable.
- Mutable iteration still traverses a map-based backing store, so order and performance characteristics are inherited from `ObjectValues`, not from a vector.

## Test/build signals
- This file is compiled only through inclusion in `json_value.cpp`, so iterator coverage depends on container iteration tests rather than standalone build targets.
- The explicit runtime error on const-to-mutable conversion is a strong behavior signal that should be preserved by regression tests.
