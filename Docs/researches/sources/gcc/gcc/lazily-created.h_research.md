# Research: sources/gcc/gcc/lazily-created.h

## Purpose
`lazily-created.h` defines a tiny reusable template for deferring construction of an expensive object until it is actually needed. The motivating comment points at diagnostics digraphs: many clients use only text sinks, so allocating graph structures eagerly would waste work.

## Important APIs and Data Structures
- `template <typename T> class lazily_created`: abstract base template for lazy ownership.
- `const T &get_or_create() const`: public accessor that constructs `T` on first use and then returns a stable reference.
- `virtual std::unique_ptr<T> create_object() const = 0`: subclass hook used to materialize the deferred object.
- `mutable std::unique_ptr<T> m_object`: cached owned instance, marked mutable so `get_or_create` can stay logically const.

## Control Flow
Callers derive from `lazily_created<T>` and implement `create_object()`. The first call to `get_or_create()` checks `m_object`, invokes `create_object()` if it is null, asserts that construction succeeded with `gcc_assert`, and returns `*m_object`. Later calls reuse the cached object with no further allocation.

## Dependencies
- Requires C++ smart pointers (`std::unique_ptr`).
- Assumes GCC assertion support via `gcc_assert`.
- Has no direct includes in the header, so users must include the surrounding GCC headers that make these names available.

## Integration Points
- This template is used by later diagnostics code to provide lazy graph materialization, including per-diagnostic graph bundles and global digraph reporting wrappers.
- The abstraction is intended for GCC internal subsystems that need deferred construction but still want deterministic ownership and a simple API.

## Risks
- `get_or_create()` returns a reference, so subclasses must ensure `create_object()` always returns a non-null pointer; otherwise the `gcc_assert` fires.
- The class has no synchronization, so it is not thread-safe for concurrent first access.
- `create_object()` is `const`, which is convenient but can hide state mutation behind logical constness; derived implementations need care.

## Test/Build Signals
- There is no local test scaffolding in the file; confidence comes from downstream users exercising first-use and repeated-use behavior.
- The main failure signal is an assertion if a subclass returns null.
- Because this header is template-only, build signals are compile-time: missing includes, invalid ownership transfers, or const-correctness issues show up immediately where instantiated.
