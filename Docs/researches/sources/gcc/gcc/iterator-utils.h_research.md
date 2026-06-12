# Research: sources/gcc/gcc/iterator-utils.h

## Purpose
`iterator-utils.h` is a lightweight header of generic iterator adapters used throughout GCC. It provides reusable range wrappers, typed derived iterators/containers, linked-list traversal helpers, and a "safe iteration" adapter that precomputes the next iterator to tolerate container mutation during loop bodies.

## Important APIs/Data Structures
- `template<typename T> struct iterator_range`
  - Holds a half-open `[begin, end)` pair.
  - Exposes `begin()`, `end()`, and `operator bool()`.
- `template<typename T, typename BaseIT> class derived_iterator`
  - Wraps an underlying iterator and yields elements statically cast to derived type `T`.
  - Provides increment, dereference, arrow, and equality operators.
- `template<typename T, typename BaseCT> class const_derived_container`
  - Presents a read-only container view whose iterators/elements are cast to derived type `T`.
  - Exposes `begin`, `end`, `front`, `back`, and `operator[]`.
- `template<typename T, typename StoredT = T> class wrapper_iterator`
  - Base iterator that stores a representation value and dereferences via `static_cast<T>`.
- `template<typename T, T *(T::*Next)() const> class list_iterator`
  - Forward iterator for linked nodes navigated by a member-function next pointer.
- `template<typename T> class safe_iterator`
  - Stores `m_current`, `m_end`, and precomputed `m_next`.
  - Uses `get_next()` and `advance()` to avoid invalidating the traversal state when the current element is erased or otherwise mutates the underlying container.
- `iterate_safely(Container range)`
  - Returns `iterator_range<safe_iterator<typename Container::const_iterator>>`.

## Control Flow
These utilities are intentionally small and inline:
1. `iterator_range` simply returns stored endpoints and can be used directly in range-style loops.
2. `derived_iterator` and `const_derived_container` route all access through an underlying iterator/container while applying `static_cast` on read.
3. `wrapper_iterator` supplies the common dereference/equality behavior for iterators implemented as stored handles.
4. `list_iterator` advances by invoking the provided member pointer `Next` on the current node.
5. `safe_iterator` computes `m_next` eagerly. `operator++` advances to the cached next element and immediately precomputes the following one, which is the key behavior that protects loops against invalidation after processing `*m_current`.
6. `iterate_safely` packages begin/end safe iterators into a standard range wrapper.

## Dependencies
- Uses variadic forwarding constructors and therefore depends on standard forwarding utilities already being available through the surrounding include context.
- Assumes underlying iterators and containers provide conventional operations such as `begin`, `end`, `front`, `back`, `operator[]`, equality, increment, and `operator->` where applicable.
- The comment in `safe_iterator::get_next()` notes an intentional avoidance of `<iterator>` and `std::next` to keep transitive include cost down.

## Integration Points
- Gives GCC code a compact way to express typed views over heterogeneous or base-typed collections without materializing copied containers.
- `list_iterator` integrates with intrusive list-like node structures common in compiler internals.
- `safe_iterator` is particularly important for passes that may remove or rewrite elements while iterating, making it a defensive utility for mutation-heavy traversal.
- `iterate_safely` provides a direct bridge from ordinary containers to mutation-tolerant loops with minimal syntax overhead.

## Risks
- `derived_iterator` and `const_derived_container` rely on `static_cast` without internal validation; incorrect assumptions about element dynamic type are unchecked here.
- `operator->` in `derived_iterator` assumes the base iterator exposes `operator->`, so it is not universally applicable to all iterator categories.
- `safe_iterator` protects only against patterns compatible with cached-next traversal; broader container invalidation rules can still break iteration if mutating one element invalidates the saved next iterator too.
- The utilities are header-only templates, so errors often surface as verbose template diagnostics at call sites rather than here.

## Test/Build Signals
- Because all functionality is inline template code, correctness is primarily signaled by successful instantiation in calling code.
- Type mismatches or missing iterator/container operations show up as compile-time template errors, which is the main safety mechanism.
- The lack of runtime assertions means misuse tends to appear either as compile failures or as downstream logic bugs in client traversals, especially for incorrect cast assumptions and invalidation-sensitive loops.
