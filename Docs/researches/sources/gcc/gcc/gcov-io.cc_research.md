# Research: sources/gcc/gcc/gcov-io.cc

## Purpose
`gcov-io.cc` is the shared implementation of gcov binary file I/O. It handles opening, locking, reading, writing, endianness detection, record positioning, string/counter encoding, and a few path/time helpers for the compiler, gcov tools, and libgcov runtime.

## Important APIs/Data Structures
- `enum gcov_file_error` tracks `NO_ERROR`, `WRITE_ERROR`, `EOF`, and `COUNTER_OVERFLOW`.
- Global singleton `gcov_var` stores the active `FILE *`, error state, mode, endianness flag, and tool-only logical position.
- Core APIs:
  `gcov_open`, `gcov_close`, `gcov_magic`, `gcov_read_unsigned`, `gcov_read_counter`, `gcov_read_string`, `gcov_read_summary`, `gcov_sync`, `mangle_path`.
- Write-side APIs enabled outside gcov-reading mode:
  `gcov_write`, `gcov_write_unsigned`, `gcov_write_string`, `gcov_write_filename`, `gcov_write_tag`, `gcov_write_length`.
- Tool/runtime helpers:
  `gcov_position`, `gcov_is_error`, `gcov_time`, and in libgcov builds `gcov_rewrite` / `gcov_write_object_summary`.

## Control Flow
The file revolves around a strict single-active-file state machine.

- `gcov_open` initializes `gcov_var`, chooses read/write/open-create behavior from `mode`, optionally acquires host file locks, and supports stdin-backed reading when built for `gcov-tool`.
- Read helpers funnel through `gcov_read_bytes` and `gcov_read_words`, which update error state and maintain logical position for stdin streams.
- `gcov_magic` validates file magic and sets `gcov_var.endian` when byte swapping is required.
- Counter and string readers decode gcov's binary representation into host values, with `gcov_read_counter` explicitly flagging overflow when the host `gcov_type` is narrower than on-disk data.
- Write helpers emit tags and later backpatch lengths by seeking to the reserved length field.
- `gcov_sync` advances to the next record either by `fseek` or, for stdin mode, by consuming bytes sequentially.
- `gcov_close` flushes/tears down the singleton state and returns the latched error code.

## Dependencies
- Standard file and OS primitives such as `fopen`, `fdopen`, `fcntl`, `_locking`, `fseek`, `fstat`, and `getcwd`
- GCC allocation and assertion utilities (`xmalloc`, `xrealloc`, `XNEWVEC`, `gcc_assert`, `fatal_error`)
- build-mode macros from `gcov-io.h` such as `IN_LIBGCOV`, `IN_GCOV_TOOL`, `GCOV_LOCKED`, and path/profile flags from the wider GCC build

## Integration Points
- Included directly by `gcov.cc` and `gcov-dump.cc`.
- Exposes the binary contract declared in `gcov-io.h`.
- Serves multiple roles depending on build defines: compiler-side emitter, gcov-tool reader, and libgcov runtime writer.
- `mangle_path` is reused by report/output naming logic in higher-level tools.

## Risks
- All state is global and singleton-scoped, so the implementation is not reentrant and assumes disciplined open/read-or-write/close sequencing.
- Mode invariants are important: comments explicitly warn that mixing read/write operations incorrectly can corrupt files.
- Behavior varies materially by build macro, so a change can silently affect compiler, tools, and runtime differently.
- `gcov_read_string` allocates per string read; callers own the resulting lifetime expectations.

## Test/Build Signals
- The file has many compile-time feature paths: locking support, stdin support, libgcov-only functions, and tool-only visibility.
- Error handling is externally observable through `gcov_is_error`, bad magic detection, EOF handling, and counter-overflow reporting.
- Good regression targets include endian-swapped files, zero-length strings, record-length backpatching, and stdin-based `gcov-tool` reads.
