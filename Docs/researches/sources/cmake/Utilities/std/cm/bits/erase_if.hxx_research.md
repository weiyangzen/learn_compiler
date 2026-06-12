# Research: sources/cmake/Utilities/std/cm/bits/erase_if.hxx

## Purpose

This header provides a simple `cm::internals::erase_if` algorithm for containers that support iterator-based `erase`. It exists as a compatibility helper for environments where `std::erase_if` is unavailable or where CMake wants a namespace-local implementation.

## Important APIs/Data Structures

- The only API is `template <typename Container, typename Predicate> void erase_if(Container& cont, Predicate pred)`.
- It relies on the container's `iterator` type, `begin()`, `end()`, and `erase(iterator)` contract.

## Control Flow

- Runtime flow is a single linear erase loop.
- The function walks from `begin()` to `end()`, applies `pred(*iter)`, and either erases in place and keeps the returned iterator or increments normally.
- The implementation is careful to reuse `cont.erase(iter)` so it stays valid after erasing the current element instead of incrementing an invalidated iterator.

## Dependencies

- There are no includes in this file because it depends only on the operations exposed by the template arguments.
- It assumes `Container::iterator` exists and that `erase(iter)` returns the next valid iterator.

## Integration Points

- The helper is designed for internal use inside the `cm` compatibility library or nearby utilities that need erase-by-predicate semantics.
- It complements the other small compatibility helpers under `cm/bits`, especially in pre-C++20 builds where the standard library may not provide the same algorithm.

## Risks

- The implementation only fits containers whose `erase` returns an iterator. Containers with different erase signatures will not compile.
- Complexity is container-dependent. For node-based containers this is usually fine, but repeated erase on sequence containers may be costly.
- The predicate is invoked on dereferenced iterators during mutation, so predicates with side effects or aliasing assumptions could behave poorly.

## Test/Build Signals

- Build validation is template-instantiation based: this helper is proven only when compiled against actual containers in downstream code.
- There are no direct tests in the file, but its compact implementation has a clear behavioral contract that downstream container tests can exercise.
