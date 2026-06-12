# Research: sources/cmake/Utilities/cmjsoncpp/include/json/allocator.h

## Purpose
`allocator.h` provides JsonCpp's secure allocator implementation, intended to zero memory before release when secure-memory mode is enabled through configuration.

## Important APIs/Data Structures
- `template <typename T> class SecureAllocator` implements the allocator API used by standard-library containers.
- Key methods:
  - `allocate(size_type n)` allocates raw storage with global `operator new`.
  - `deallocate(pointer p, size_type n)` wipes the memory with `memset_s` before `operator delete`.
  - `construct(pointer p, Args&&... args)` uses placement new.
  - `destroy(pointer p)` explicitly invokes the destructor.
  - `max_size()`, `address(...)`, and `rebind` provide standard allocator support.
- Equality operators for allocators always return true/false respectively, reflecting stateless allocator semantics.

## Control Flow
- At runtime the main control point is `deallocate()`: every release zeroes the storage first, then frees it.
- The header itself is template-only, so behavior is instantiated only for containers selected by `Json::Allocator` in `config.h`.
- `#pragma pack(push/pop)` is used around the namespace contents for non-SunPro compilers, mirroring the rest of JsonCpp's ABI-handling style.

## Dependencies
- Includes `<cstring>` for `memset_s` and `<memory>` for allocator-related utilities.
- Integrated through `config.h`, which conditionally aliases `Json::Allocator<T>` to either `SecureAllocator<T>` or `std::allocator<T>`.

## Integration Points
- `Json::String` and related stream/string typedefs in `config.h` use `Json::Allocator<char>`, so secure-memory mode directly affects string storage.
- Any container in JsonCpp that chooses the `Allocator` alias inherits the zero-on-free behavior when `JSONCPP_USING_SECURE_MEMORY` is non-zero.

## Risks
- `memset_s` availability is platform-sensitive; this header assumes a suitable definition is available via the build environment or standard library.
- Zeroing memory before delete adds overhead to deallocation-heavy workloads.
- Secure-memory guarantees only apply where this allocator is actually used; raw allocations elsewhere in JsonCpp are unaffected.

## Test/Build Signals
- Secure memory is compile-time selectable through macros in `version.h`/`config.h`, so testing should cover both secure and default allocator modes if the project enables the feature.
- This file is header-only; build failures are likely to surface as template or symbol issues in downstream users rather than here directly.
