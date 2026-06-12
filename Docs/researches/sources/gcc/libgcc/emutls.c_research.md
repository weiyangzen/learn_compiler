# Research: sources/gcc/libgcc/emutls.c

## Purpose
`emutls.c` implements emulated thread-local storage for targets or runtime environments that cannot use native TLS. It gives each thread its own storage instance for compiler-generated `__thread` variables through libgcc helper calls.

## Important APIs/data structures
- `struct __emutls_object` describes one TLS variable: size, alignment, location metadata, and optional template bytes.
- `struct __emutls_array` is the per-thread expandable slot array holding materialized TLS instances.
- Exported entry points are `__emutls_get_address` and `__emutls_register_common`.
- Internal helpers include `emutls_alloc`, `emutls_init`, and `emutls_destroy`.

## Control flow
- `__emutls_get_address` first checks whether threading is active. In single-threaded mode it lazily allocates one shared instance in `obj->loc.ptr`.
- In threaded mode it lazily assigns a slot number to the TLS object with atomic load/store and a mutex-protected global counter.
- It then fetches the calling thread’s `__emutls_array`, expands it if needed, allocates the slot contents on first access, and returns the per-thread pointer.
- `__emutls_register_common` merges duplicate/common declarations by keeping the largest size, strictest alignment, and a template when compatible.

## Dependencies
- Includes GCC target headers and `gthr.h` for the abstract thread API.
- Uses `malloc`, `calloc`, `realloc`, `free`, `memcpy`, `memset`, and `abort`.
- Threaded behavior requires `__GTHREADS` support and gthread primitives such as `__gthread_key_create`, `__gthread_getspecific`, and `__gthread_setspecific`.

## Integration points
- GCC emits calls to these helpers for emulated TLS variables and treats them as builtins, which is why the file suppresses builtin declaration mismatch warnings.
- The `EMUTLS_ATTR` macro lets targets adjust linkage or visibility, for example by making definitions weak.
- Thread teardown integrates through the thread-library key destructor so allocated TLS instances are reclaimed automatically.

## Risks
- Alignment is implemented manually rather than with `posix_memalign`, so pointer arithmetic must stay correct on every target ABI.
- Single-threaded and multithreaded modes share the same object metadata but different storage semantics, which can hide race assumptions if thread activation changes late.
- Allocation failures abort the process; there is no recovery path.

## Test/build signals
- Successful threaded builds require working gthread support; otherwise only the single-thread fallback is usable.
- Useful runtime signals are per-thread isolation, template initialization correctness, alignment-sensitive TLS objects, and cleanup on thread exit.
- The file is self-contained and has no dedicated tests here, so integration testing through compiler-emitted emulated TLS code is the main signal.
