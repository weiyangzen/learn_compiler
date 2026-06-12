# Research: sources/gcc/libffi/src/tramp.c

## Purpose
This file implements libffi's static trampoline allocator and lifecycle API for platforms that support `FFI_EXEC_STATIC_TRAMP`. It manages executable code-table mappings plus adjacent writable parameter tables so closures can dispatch through prebuilt trampoline code without generating writable-executable memory on demand.

## Important APIs/data structures
- Public API: `ffi_tramp_is_supported`, `ffi_tramp_alloc`, `ffi_tramp_set_parms`, `ffi_tramp_get_addr`, `ffi_tramp_free`.
- Architecture callback: weak `ffi_tramp_arch(size_t *tramp_size, size_t *map_size)` supplies the code table base and layout.
- Core structures: `struct tramp_table`, `struct tramp_parm`, `struct tramp`, `struct tramp_globals`.
- State enum: `TRAMP_GLOBALS_UNINITIALIZED`, `TRAMP_GLOBALS_PASSED`, `TRAMP_GLOBALS_FAILED`.

## Control flow
- Initialization starts in `ffi_tramp_init`, which asks the architecture for trampoline metadata, validates page-size constraints, and initializes OS-specific backing via either the mapped libffi binary or a temporary executable file.
- `tramp_table_alloc` lazily creates a table only when no free trampolines remain, maps executable code plus writable parameter space, and builds a free list of `struct tramp`.
- `ffi_tramp_alloc` locks global state, initializes if needed, allocates a table if necessary, removes one trampoline from the free list, and returns the opaque trampoline handle.
- `ffi_tramp_set_parms` updates the per-trampoline parameter block with `target` and `data`, which the architecture-specific code table later reads.
- `ffi_tramp_free` returns the trampoline to its table; empty fully-free tables can be torn down to avoid stockpiling mappings.
- When `FFI_EXEC_STATIC_TRAMP` is disabled, the same API degrades to stubs returning unsupported/null.

## Dependencies
- Uses `ffi.h`, `ffi_common.h`, `tramp.h`, POSIX file APIs, `mmap`, `pthread_mutex`, and Linux/Cygwin-specific `/proc` or temp-file helpers.
- Depends on `open_temp_exec_file()` from `tramp.h` support code.
- Requires architecture sources such as x86 files in this subset to provide `ffi_tramp_arch` and a `trampoline_code_table`.

## Integration points
- Closure preparation code in x86 backends checks for static trampoline presence and then calls `ffi_tramp_set_parms` instead of emitting a fully dynamic trampoline.
- The mapping design assumes each code slot has a same-sized adjacent writable parameter slot, enabling PC-relative lookup from trampoline code.
- Platform support is intentionally narrow here: Linux and Cygwin are implemented, other OSes fall back to unsupported unless extended elsewhere.

## Risks
- The code assumes executable remapping and adjacent mapping behavior that may fail under stricter kernel or signing policies.
- `struct tramp_parm` must fit inside one trampoline-sized parameter block; architecture changes to very small trampolines would break this invariant.
- Thread safety relies on a single global mutex; misuse outside these APIs would race on parameter writes or free-list state.
- If `/proc/<pid>/maps` parsing or binary remapping fails and temp executable files are also blocked, static trampolines become unavailable.

## Test/build signals
- Entire implementation is gated by `FFI_EXEC_STATIC_TRAMP`, so many builds compile only the stubbed path.
- Linux/Cygwin conditionals and executable mapping logic are strong build signals that this code is platform-sensitive.
- There are no local tests in this file, but closure/trampoline behavior is indirectly exercised by libffi closure tests on architectures that opt into static trampolines.
