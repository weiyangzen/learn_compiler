# Research: sources/gcc/libbacktrace/internal.h

## Purpose
`internal.h` is the central private contract for `libbacktrace`. It defines the internal `backtrace_state` layout, callback typedefs, atomic abstraction layer, memory/view/vector helpers, DWARF section contracts, and the object-format backend entrypoints that files like `fileline.c`, `elf.c`, and `macho.c` share.

## Important APIs/Data Structures
- `struct backtrace_state`: private global state containing the executable filename, threading flag, locks, cached `fileline_fn`/`syminfo_fn`, backend-owned data pointers, initialization-failure bit, and allocator freelist metadata.
- `typedef int (*fileline)(...)` and `typedef void (*syminfo)(...)`: internal callback signatures cached inside `backtrace_state`.
- Atomic helper macros/functions such as `backtrace_atomic_load_pointer`, `backtrace_atomic_store_pointer`, and `backtrace_atomic_store_int`: provide a portability layer over compiler atomics or legacy sync builtins.
- File/view APIs: `backtrace_open`, `backtrace_get_view`, `backtrace_release_view`, `backtrace_close`.
- Allocation/vector APIs: `backtrace_alloc`, `backtrace_free`, `struct backtrace_vector`, `backtrace_vector_grow`, `backtrace_vector_finish`, `backtrace_vector_release`, and inline `backtrace_vector_free`.
- Backend dispatch API: `backtrace_initialize(...)`, implemented by the selected object-format backend.
- DWARF contracts: `enum dwarf_section`, `struct dwarf_sections`, forward declaration of `struct dwarf_data`, and `backtrace_dwarf_add(...)`.
- `struct libbacktrace_base_address`: abstraction for normal base addresses or FDPIC relocation mappings.
- `struct backtrace_call_full` and the `backtrace_syminfo_to_full_*` adapters used when symbol data must stand in for full file/line records.
- Test hooks for compressed debug section support: `backtrace_uncompress_zdebug`, `backtrace_uncompress_zstd`, and `backtrace_uncompress_lzma`.

## Control Flow
As a header, `internal.h` does not execute control flow itself, but it shapes almost every runtime path in the library. Public APIs in `fileline.c` operate on `struct backtrace_state`, backend loaders call `backtrace_initialize(...)`, and parser backends populate `state->fileline_fn` and `state->syminfo_fn` using the callback types declared here. DWARF-capable backends construct `struct dwarf_sections` and pass them to `backtrace_dwarf_add(...)` using the exact section ordering fixed by `enum dwarf_section`.

The header also defines the library’s concurrency model. Non-threaded callers may read/write state fields directly; threaded callers are expected to use the provided atomic helpers around function pointers and flags. That split is visible throughout `fileline.c`, `elf.c`, and `macho.c`.

## Dependencies
- Assumes `sys/types.h` and `backtrace.h` were already included.
- Depends on configure-provided feature macros such as `HAVE_ATOMIC_FUNCTIONS`, `HAVE_SYNC_FUNCTIONS`, `HAVE_LINK_H`, and FDPIC-related definitions.
- Uses compiler feature detection for GCC versioning and `__has_attribute`.

## Integration Points
- Included by nearly every implementation file in `libbacktrace`.
- The `backtrace_initialize(...)` declaration is the single format-neutral handoff from `fileline.c` into ELF, Mach-O, PE/COFF, XCOFF, or other backend implementations.
- `enum dwarf_section` names and ordering are consumed by backends that collect section blobs and by the DWARF parser that interprets them.
- The test-only decompression declarations tie production parser code to standalone unit tests.

## Risks
- This header is a high-coupling point: changes to `struct backtrace_state` or callback signatures ripple across the entire library.
- The fallback atomic definitions intentionally abort if called without backend support, so incorrect feature detection can turn benign races into hard process termination.
- Internal/private boundaries are enforced by convention rather than separate compilation units, which makes it easy for backend files to depend on incidental details.

## Test/Build Signals
- Successful compilation across many platforms depends on the portability branches in this header resolving correctly.
- The explicit comments around `backtrace_initialize(...)`, DWARF sections, and decompression hooks are strong signals about expected subsystem boundaries and unit-test targets.
- The presence of inline helpers like `backtrace_vector_free(...)` indicates this header is not just declarative; compile coverage should include multiple translation units to catch ODR or macro-configuration issues.
