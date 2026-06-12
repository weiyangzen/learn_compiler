# Research: sources/gcc/include/libiberty.h

## Purpose
This header is the central declaration surface for libiberty utility routines. It aggregates process execution helpers, allocation wrappers, argument-vector utilities, path and temporary-file helpers, errno and signal name translation, fallback libc declarations, and convenience macros used broadly across GNU toolchain components.

## Important APIs/data structures
- Stream and argv utilities: `unlock_stream`, `unlock_std_streams`, `fopen_unlocked`, `buildargv`, `freeargv`, `dupargv`, `expandargv`, `writeargv`, `countargv`.
- Path helpers: `basename`, `lbasename`, `dos_lbasename`, `unix_lbasename`, `ldirname`, `lrealpath`, `make_relative_prefix`, `make_relative_prefix_ignore_links`.
- Allocation and fatal wrappers: `xmalloc`, `xrealloc`, `xcalloc`, `xstrdup`, `xstrndup`, `xmemdup`, `xmalloc_failed`, `xexit`, `xatexit`.
- Temporary-file and filesystem helpers: `choose_tmpdir`, `choose_temp_base`, `make_temp_file`, `make_temp_file_with_prefix`, `unlink_if_ordinary`, `fdmatch`, `is_valid_fd`.
- Diagnostics and translation helpers: `strerrno`, `strtoerrno`, `xstrerror`, `strsigno`, `strtosigno`, `errno_max`, `signo_max`.
- Process execution surface:
  - `struct pex_obj` via opaque pointer
  - `pex_init`, `pex_run`, `pex_run_in_environment`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`, `pex_read_err`, `pex_get_status`, `pex_get_times`, `pex_free`, `pex_one`
  - legacy `pexecute` and `pwait`
  - `struct pex_time`
- Allocation macros: `XNEW`, `XCNEW`, `XNEWVEC`, `XRESIZEVEC`, `XOBNEW`, and related typed wrappers.
- String and formatting helpers: `concat`, `reconcat`, `concat_length`, `concat_copy`, `concat_copy2`, `xasprintf`, `xvasprintf`.
- Global state declarations such as `libiberty_concat_ptr`, `libiberty_optr`, `libiberty_nptr`, `libiberty_len`, and `_hex_value`.

## Control flow
This file contains declarations and macros rather than implementations, so its control flow is declarative and consumer-driven. The closest thing to internal flow is in the macro layer: typed allocation macros route to `alloca`, `xmalloc`, `xcalloc`, `xmemdup`, or `obstack_alloc`; `ACONCAT` chooses stack allocation sized by `concat_length`; `MAX_ALLOCA_SIZE` documents when callers should avoid oversized stack use. For process execution, the declared API implies a lifecycle of `pex_init`, one or more `pex_run` or input/output setup calls, status or timing retrieval, then `pex_free`.

## Dependencies
- Includes `ansidecl.h`, `<stddef.h>`, `<stdarg.h>`, and `<stdio.h>`.
- Assumes optional libc and platform facilities through many feature-test macros such as `HAVE_DECL_BASENAME`, `HAVE_DECL_ASPRINTF`, `HAVE_LONG_LONG`, and `GCC_VERSION`.
- Some macros assume `alloca`, `free`, and obstack APIs are available in the including translation unit or its wider environment.
- The `pex_*` family depends on an implementation elsewhere that manages subprocesses, pipes, temp files, and status collection.

## Integration points
`libiberty.h` is a broad integration layer shared by GCC, binutils, gdb-adjacent code, and other GNU tooling. Its declarations smooth over libc variation by supplying fallback prototypes and consistent wrappers. The `pex_*` API is particularly important for compiler driver and linker style components that need portable subprocess orchestration, while the `x*` allocation family standardizes failure handling across the codebase.

## Risks
- The surface area is large and mixes allocation, process control, path handling, and fallback libc declarations, so namespace collisions and inconsistent inclusion assumptions are a real risk.
- Many declarations are gated by feature macros; misconfigured builds can expose duplicate prototypes or hide needed ones.
- Several macros evaluate sizes and use `alloca`, which can create stack pressure or lifetime confusion if callers treat stack-allocated results as heap-backed data.
- The presence of globals such as `libiberty_concat_ptr` and hex tables means some routines likely rely on shared mutable state.
- Because the file provides declarations only, behavior contracts such as ownership, thread safety, and exact error semantics are not uniformly enforceable from the header.

## Test/build signals
This header is heavily instrumented for portability at compile time: feature-macro branches, fallback prototypes, `ATTRIBUTE_*` annotations, and typed allocation macros are all build signals. Any broad GNU toolchain build will exercise inclusion correctness here. Runtime coverage is also likely high because the declared utilities span argument parsing, temporary-file creation, subprocess execution, formatting, and memory allocation paths used throughout the project.
