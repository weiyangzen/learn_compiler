# Research: sources/gcc/libcpp/files.cc

## Purpose
`files.cc` is libcpp's file-system and include-stack implementation. It resolves `#include`, `#include_next`, `#import`, `#embed`, header-unit probing, and precompiled-header side paths into `_cpp_file` records, manages file-content caching, records dependency edges, and converts file bytes into buffers that can be pushed onto the preprocessor input stack.

## Important APIs/Data Structures
- `_cpp_file` is the central per-file record. It stores the spelled name, resolved path, optional `.gch` path, lazily computed directory name, `stat` data, file descriptor, read buffer pointers, include-guard macro, search-path directory, stack count, and flags such as `once_only`, `dont_read`, `buffer_valid`, `deferred_error`, `embed`, and `header_unit`.
- `cpp_file_hash_entry` is the cache node keyed by include spelling plus starting directory. It can point either to a file result or to a synthetic `cpp_dir` entry when `start_dir == NULL`.
- `file_hash_entry_pool` amortizes cache-node allocation for file and directory hash tables.
- Public entry points in this file include `_cpp_find_file`, `_cpp_stack_file`, `_cpp_stack_include`, `_cpp_stack_embed`, `_cpp_find_header_unit`, `cpp_probe_header_unit`, `cpp_included`, `cpp_included_before`, `cpp_push_include`, `cpp_push_default_include`, `cpp_set_include_chains`, `cpp_clear_file_cache`, `cpp_make_system_header`, and `cpp_get_converted_source`.
- PCH support uses `pch_open_file`, `validate_pch`, `_cpp_save_file_entries`, `_cpp_read_file_entries`, and `check_file_against_entries`, with `pchf_entry` storing file size, MD5 checksum, and `once_only` state.

## Control Flow
- Include resolution starts in `search_path_head`, which selects the initial `cpp_dir` chain based on directive kind, angle-bracket mode, current includer, `quote_ignores_source_dir`, and special handling for command-line includes and absolute paths.
- `_cpp_find_file` first probes the hashed cache by spelled name plus start directory. On a miss it allocates a fresh `_cpp_file`, iterates the directory chain, calls `find_file_in_dir`, and caches both the exact start point and common chain heads (`quote_include`, `bracket_include`, `embed_include`) for later reuse.
- `find_file_in_dir` constructs a candidate path via `dir->construct`, `append_file_to_dir`, or `remap_filename`, optionally canonicalizes it, checks the nonexistent-file cache, optionally intercepts with PCH lookup, and finally calls `open_file`.
- `open_file` normalizes platform-specific failures such as directories and `ENOTDIR`, then captures `fstat` data into `_cpp_file::st`.
- `read_file` and `read_file_guts` lazily materialize file contents. `read_file_guts` reads bytes from regular files or streams, grows buffers for non-regular inputs, emits diagnostics for oversized or short reads, and converts the input via `_cpp_convert_input`.
- `_cpp_stack_include` ties resolution to preprocessing. After lookup, it skips idempotent files, optionally asks `translate_include` to synthesize module-import text, and then delegates to `_cpp_stack_file` or `_cpp_stack_translated_file`.
- `_cpp_stack_file` ensures the content is readable and unique, adds dependency edges, pushes a `cpp_buffer`, resets multiple-include state, and finishes with `_cpp_post_stack_file`, which creates the new ordinary line map and file-change callbacks.
- `#embed` handling is separate. `_cpp_stack_embed` can either load bytes from a resource or decode inline `gnu::base64` content, then `finish_embed` converts the bytes into a token stream of `CPP_NUMBER`, `CPP_COMMA`, and chunked `CPP_EMBED` tokens.
- Cleanup paths are explicit: `_cpp_cleanup_files` tears down hash tables, obstacks, pools, and all `_cpp_file` allocations; `cpp_clear_file_cache` performs full reset/reinit.

## Dependencies
- Direct includes: `cpplib.h`, `internal.h`, `mkdeps.h`, `obstack.h`, `hashtab.h`, `md5.h`, and `<dirent.h>`, plus platform headers through `system.h`.
- Runtime dependencies visible from this file include hash tables (`htab_*`), dependency emission (`deps_add_dep`), line-map updates (`_cpp_do_file_change`, `linemap_line_start`), charset conversion (`_cpp_convert_input`), diagnostics (`cpp_error_at`, `cpp_errno_filename`), and callback hooks on `cpp_reader::cb`.
- The file relies heavily on `cpp_reader` state configured elsewhere: include chains, callback table, options, line table, buffer stack, and dependency buffer.

## Integration Points
- `cpplib.h` exports many of the interfaces implemented here, so the rest of libcpp and GCC front ends consume this file through the public preprocessor API.
- `mkdeps.h` integration is direct: include success and some missing-file cases are recorded as dependency edges or structured module dependencies.
- `line-map.h` integration happens through file-entry and file-leave transitions, line starts, location comparisons, and location-based caching in `cpp_included_before`.
- PCH integration is bidirectional: normal include lookup can redirect to `.gch`, and PCH save/restore persists file fingerprints to suppress duplicate work later.
- Header-unit and module translation hooks integrate through `translate_include`, `_cpp_find_header_unit`, and `cpp_probe_header_unit`.

## Risks
- Caching is keyed by spelled include name plus search start directory, not by canonical inode identity. The file comments note that path spellings like extra `./` segments reduce cache hits and can force redundant work.
- `_cpp_file` shares mutable state across cache entries without reference counting. The code relies on process-wide lifetime and careful cleanup order rather than precise ownership.
- `#embed` has several size and offset overflow checks; mistakes there would become memory-growth or token-count bugs, so the defensive arithmetic is important.
- PCH validity depends on callbacks and MD5 fingerprints. Invalid callbacks or stale `.gch` side files can redirect resolution down surprising paths.
- Duplicate-file suppression for once-only behavior falls back to comparing timestamps, sizes, and sometimes full file contents; aliasing and non-regular files remain complicated cases.

## Test/Build Signals
- The file is not standalone and has no local tests. It is built as part of libcpp and is tightly coupled to `cpp_reader`, `line_maps`, hash tables, dependency generation, and diagnostics.
- There are many portability branches (`VMS`, `__DJGPP__`, `_WIN32`, DOS path handling), which signals broad platform coverage pressure and a need for build validation across host environments.
- Assertions and diagnostics are embedded in failure paths for oversized files, block devices, invalid base64, invalid PCH, and missing include paths, giving concrete runtime signals when behavior regresses.
