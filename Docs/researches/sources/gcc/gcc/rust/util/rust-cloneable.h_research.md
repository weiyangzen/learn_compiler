# Research: sources/gcc/gcc/rust/util/rust-cloneable.h

## Purpose
This header provides a wrapper and delegate protocol for types that need custom deep-copy behavior rather than raw copy construction or assignment.

## Important APIs/data structures
- `template <typename T> struct CloneableDelegate` is the extension point; users specialize it with a static `clone` function.
- `template <typename T> class Cloneable` owns a `T inner` and routes copy construction/assignment through `CloneableDelegate<T>::clone`.
- General specialization `CloneableDelegate<std::vector<T>>` deep-clones vectors by cloning each element through `CloneableDelegate<T>`.

## Control flow
- Normal construction forwards arbitrary arguments to `inner`.
- Copy construction calls `CloneableDelegate<T>::clone(other.inner)` and forwards the cloned result back into the wrapper constructor.
- Copy assignment does the same, while move operations are defaulted.
- `get()` exposes mutable or const access to the wrapped object.

## Dependencies
- Includes `rust-system.h`.
- Assumes appropriate `CloneableDelegate<T>` specializations exist for any wrapped nontrivial type.

## Integration points
- Useful for AST/HIR objects that need ownership-preserving clone semantics but still want wrapper-level copy behavior.
- The vector specialization indicates it is intended to compose across container fields in tree-like frontend data structures.

## Risks
- The primary template `CloneableDelegate<T>` is empty, so using `Cloneable<T>` without a matching specialization fails at compile time.
- Copy assignment from arbitrary `Arg` bypasses clone logic and assigns directly to `inner`; that is convenient but can weaken invariants if callers pass raw values unexpectedly.
- There is no pointer/null safety beyond the wrapped type’s own semantics.

## Test/build signals
- No tests or selftests are present.
- Template misuse surfaces as compile-time errors, which helps detect missing delegate specializations early.
