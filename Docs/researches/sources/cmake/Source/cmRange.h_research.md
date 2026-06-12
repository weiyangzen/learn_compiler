# Research: sources/cmake/Source/cmRange.h

## Purpose
Provides small header-only range and iterator adapters used throughout CMake for cleaner traversal, filtering, transformation, and reverse iteration.

## Important APIs/data structures
Defines `RangeIterators::FilterIterator`, `RangeIterators::TransformIterator`, and `cmRange<Iter>`. Helper factories `cmMakeRange` and `cmReverseRange` create `cmRange` objects from iterators or containers.

## Control flow
The iterators are lazy adapters. `FilterIterator` advances until its predicate succeeds and supports `++`/`--`; `TransformIterator` applies a function on dereference without modifying the underlying range. `cmRange` wraps begin/end iterators and adds small combinators like `advance`, `retreat`, `all_of`, `any_of`, `none_of`, `filter`, and `transform`.

## Dependencies
Only uses standard headers: `<algorithm>`, `<functional>`, and `<iterator>`. It is template-only, so all behavior is instantiated at call sites.

## Integration points
This header underpins many command parsers and utility loops in the surrounding CMake sources, especially code that wants STL-compatible ranges without bringing in a larger range library.

## Risks
`FilterIterator::operator--` assumes there is a preceding element satisfying the predicate, so misuse can underflow. The adaptors advertise bidirectional iteration, which means callers must only use them with iterators that actually support those semantics.

## Test/build signals
There are no local tests or assertions beyond template typing. Build coverage comes indirectly from the many consumers that instantiate these templates.
