# Research: sources/gcc/gcc/auto-obstack.h

## Purpose
`auto-obstack.h` defines a minimal RAII wrapper around GCC's `obstack` allocator. Its role is to make temporary obstack-backed allocation exception-safe and scope-bound in C++ code by automatically initializing the obstack on construction and freeing all storage on destruction.

## Important APIs/data structures
- `struct auto_obstack` is the only data structure in the file. It owns one `obstack m_obstack`.
- `auto_obstack()` calls `obstack_init(&m_obstack)`.
- `~auto_obstack()` calls `obstack_free(&m_obstack, NULL)`, which releases all storage owned by the obstack.
- `operator obstack &()` exposes the wrapped object for APIs that expect a raw `obstack&`.
- Convenience helpers `grow(const void *src, size_t length)`, `object_base() const`, and `object_size() const` forward to common obstack operations used while assembling a variable-sized object.

## Control flow
- Control flow is intentionally trivial and lifetime-driven. Construction initializes the underlying allocator state, callers append bytes with `grow()`, observe in-progress object boundaries with `object_base()` and `object_size()`, and destruction frees the entire arena automatically when the wrapper leaves scope.
- The implicit conversion operator allows the wrapper to integrate into existing code without changing callees that already accept an `obstack`.

## Dependencies
- The wrapper depends on the C obstack API and its macros/functions: `obstack_init`, `obstack_free`, `obstack_grow`, and `obstack_object_size`.
- It also depends on `size_t` and the layout of `struct obstack`, including access to `m_obstack.object_base`.
- This header assumes the including translation unit has already provided the necessary obstack declarations; it does not include additional headers itself.

## Integration points
- Any GCC subsystem that currently uses manual `obstack` setup/teardown can include this header to switch to stack-based lifetime management without changing downstream APIs.
- The conversion operator is the key integration hook because it preserves compatibility with existing helper functions that operate directly on `obstack`.
- The wrapper is especially suitable for temporary formatting, token accumulation, or synthesized buffer-building code where all allocations should disappear at scope exit.

## Risks
- The header performs no copy/move suppression. If an `auto_obstack` instance were accidentally copied, the raw `obstack` state could be duplicated unsafely and lead to double-free or corrupted allocator state. Safe usage therefore depends on non-copying conventions or compiler-generated copy elision contexts.
- `object_base()` exposes internal obstack storage directly; callers must obey obstack lifetime rules and not retain pointers beyond the wrapper's scope.
- Because the header omits includes, misuse is possible if a translation unit includes it before bringing in obstack declarations.

## Test/build signals
- The file is very small and contains no dedicated assertions or tests, so confidence comes mainly from straightforward RAII structure and integration testing in users of the wrapper.
- Its 2024-2026 copyright range and isolated scope suggest it is a relatively recent utility header, so downstream build coverage may still be narrower than for older GCC infrastructure.
