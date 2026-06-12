# Research: sources/gcc/libffi/src/closures.c

## Purpose
This file implements libffi's closure-memory allocator: it returns writable closure objects plus an executable entry address suitable for trampoline code. The implementation is heavily split by platform and hardening mode, covering NetBSD dual mappings, Mach trampoline tables, Linux/Cygwin/Windows executable-memory handling, and a plain `malloc` fallback where writable memory is already executable.

## Important APIs/Data Structures
- `ffi_closure_alloc(size_t size, void **code)`: allocates closure storage and produces the callable code pointer.
- `ffi_closure_free(void *ptr)`: frees closure storage, and on hardened platforms also frees executable mappings or trampoline handles.
- `ffi_data_to_code_pointer(void *data)`: converts a writable closure pointer back into the callable code address.
- `ffi_tramp_is_present(void *ptr)`: reports whether the closure uses a separate trampoline object.
- `struct ffi_trampoline_table` and `struct ffi_trampoline_table_entry`: Mach-only free-list allocator for prebuilt trampoline slots.
- Global state such as `ffi_trampoline_tables`, `execfd`, `execsize`, and `open_temp_exec_file_mutex` coordinates shared executable backing storage.

## Control Flow
- NetBSD `PROT_MPROTECT` path maps one RW segment, remaps a duplicate RX segment, stores allocation metadata in a small header, and returns paired data/code addresses.
- Mach `FFI_EXEC_TRAMPOLINE_TABLE` path allocates a table containing a writable config page plus an executable trampoline page, then hands out trampoline slots from a mutex-protected free list.
- `FFI_MMAP_EXEC_WRIT` path embeds `dlmalloc.c`, overrides its `mmap`/`munmap` hooks, and tries direct executable mappings first. If policy blocks RWX mappings, it falls back to a temporary executable file mapped twice, once writable and once executable.
- The generic fallback simply calls `malloc`, points `*code` at the same memory, and frees with `free`.

## Dependencies
- Internal headers: `fficonfig.h`, `ffi.h`, `ffi_common.h`, `tramp.h`.
- OS APIs: `mmap`, `mremap`, `mprotect`, `munmap`, `vm_allocate`, `vm_remap`, `vm_protect`, `memfd_create`, `mkstemp`, `pthread_mutex_*`, mount-table parsing, SELinux and PaX probes.
- Internal allocator/trampoline helpers: embedded `dlmalloc.c`, `ffi_tramp_alloc`, `ffi_tramp_get_addr`, `ffi_tramp_free`, `ffi_tramp_is_supported`.

## Integration Points
- Architecture-specific closure setup code calls `ffi_closure_alloc` before populating a trampoline buffer.
- `ffi_data_to_code_pointer` supports callers that keep the writable closure pointer but later need the callable PC value.
- The temporary-file executable mapping path is designed specifically to cooperate with the embedded allocator's segment bookkeeping.

## Risks
- Behavior is compile-time and OS-policy dependent; an unsupported branch can fail only on hardened deployments.
- The temp-file fallback depends on finding a writable and executable filesystem, which can fail in locked-down environments.
- Global allocator state (`execfd`, trampoline-table list) requires correct locking and can be sensitive to teardown ordering.
- Segment-offset tricks assume flat pointer arithmetic; the source notes segmented-address architectures as a concern.

## Test/Build Signals
- There are no standalone tests in this file; confidence comes from successful target-specific closure tests and runtime trampoline invocation.
- Heavy use of feature macros (`FFI_MMAP_EXEC_WRIT`, `FFI_EXEC_TRAMPOLINE_TABLE`, `FFI_CLOSURE_FREE_CODE`, OS defines) means build configuration materially changes behavior.
- The code uses `assert`, mutexes, and explicit error returns rather than silent fallback in the hardened paths.
