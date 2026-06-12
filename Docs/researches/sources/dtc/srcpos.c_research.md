# Research: sources/dtc/srcpos.c

## Purpose
Implements DTC source-file tracking and source-position formatting. The file manages include search paths, push/pop of nested source files, line/column accounting, and conversion of source positions into error-report strings.

## Important APIs/Data Structures
- `struct search_path` is a private linked list used to maintain include/search directories in insertion order.
- Global state `search_path_head`, `search_path_tail`, `current_srcfile`, `depfile`, `initial_path`, `initial_pathlen`, and `initial_cpp` coordinates file resolution and diagnostic formatting across the parse.
- Key exported routines are ``srcfile_relative_open()`, `srcfile_push()`, `srcfile_pop()`, `srcfile_add_search_path()`, `srcpos_update()`, `srcpos_copy()`, `srcpos_extend()`, `srcpos_free()`, `srcpos_string()`, `srcpos_string_first()`, `srcpos_string_last()`, `srcpos_verror()`, `srcpos_error()`, `srcpos_set_line()``.
- Uses utility helpers from the included headers such as `xmalloc()`, `xstrdup()`, `xasprintf()`, `join_path()`, `die()`, and `fprint_path_escaped()`.

## Control Flow
- Relative file opens go through `fopen_any_on_path()`: current source directory first, then each registered search path.
- `srcfile_push()` enforces `MAX_SRCFILE_DEPTH`, opens the next source, records directory/name/line state, and chains it to `current_srcfile`.
- `srcpos_update()` stamps the starting location, scans consumed text for newlines, updates the active file cursor, then writes the ending location.
- Formatting helpers build single-position or include-stack strings, and `srcpos_verror()`/`srcpos_error()` route them into diagnostics.
- `srcpos_set_line()` handles preprocessor line remapping and resets the "initial path" baseline on the first CPP-originated location.

## Dependencies
- Direct includes: `stdio.h`, `dtc.h`, `srcpos.h`.
- Depends on memory/string/error helpers declared through the DTC utility headers and on `errno`/`strerror()` semantics from the broader build environment.

## Integration Points
- `srcpos.h` exposes the public contract and Bison/Yacc location macro wiring used by parser code.
- Diagnostic emitters elsewhere in DTC can call `srcpos_error()`/`srcpos_verror()` to attach location context.
- `depfile` support means successful opens also contribute escaped paths to dependency generation output.

## Risks
- `srcfile_pop()` intentionally leaks `srcfile_state` allocations because parse locations may still reference them; this avoids dangling pointers but can accumulate memory on very large parses.
- Include recursion protection is depth-based only, so a broad but shallow include graph is allowed while a legitimate deep chain can hard-fail at 200 levels.
- Path shortening depends on the first opened path baseline and slash-count heuristics, so unusual path rewrites can alter comment-style location formatting.

## Test/Build Signals
- project support file rather than a standalone test.
- No dedicated signal in the listed test harness is visible here; behavior is validated indirectly by consumers.
