# Research: sources/gcc/gcc/fortran/scanner.cc

## Purpose
`scanner.cc` is the gfortran front end's source ingestion and character scanning layer. It loads the main source and recursively included files into memory, normalizes them into `gfc_linebuf` nodes, tracks source-file transitions for diagnostics and debug info, and exposes character-by-character APIs that flatten Fortran continuation rules and skip comments. It also bridges preprocessor `#line` state back into Fortran source locations.

## Important APIs and Data Structures
- `gfc_scanner_init_1()` and `gfc_scanner_done_1()` initialize and tear down scanner-owned global state such as the file stack and in-memory line list.
- Include-path management is centered on `gfc_directorylist`, `include_dirs`, and `intrinsic_modules_dirs`, with `gfc_add_include_path()`, `gfc_add_intrinsic_modules_path()`, `gfc_check_include_dirs()`, and `gfc_release_include_path()`.
- File loading and nesting are handled through `gfc_file` objects linked via `file_head` and `current_file`; `get_file()` pushes a new file record and seeds GCC linemap state.
- Source text storage is a linked list of `gfc_linebuf` nodes rooted at `line_head`/`line_tail`. Each line buffer stores the text, location, truncation flag, owning file, and debug-emission state.
- `gfc_current_locus` is the mutable scan cursor. `next_char()`, `gfc_next_char_literal()`, `gfc_next_char()`, `gfc_peek_char()`, and `gfc_peek_ascii_char()` advance or inspect that cursor.
- Comment/directive state is tracked in process-global flags and loci: `continue_flag`, `end_flag`, `gcc_attribute_flag`, `openmp_flag`, `openacc_flag`, `continue_count`, `continue_line`, and the paired `*_locus` markers.
- Utility routines such as `gfc_widechar_to_char()`, `gfc_char_to_widechar()`, `gfc_wide_tolower()`, `gfc_wide_strncasecmp()`, and `gfc_wide_strlen()` support the front end's `gfc_char_t` wide-character representation.
- File-change notifications for debug hooks are buffered in `file_changes[]` entries, each recording filename, line, and the `gfc_linebuf` where the transition should be emitted.

## Control Flow
- Scanner startup clears all file and line lists, continuation counters, and end-of-input state in `gfc_scanner_init_1()`.
- `gfc_new_file()` chooses the load path:
  - optionally pre-includes `flag_pre_include`,
  - optionally preprocesses through libcpp,
  - then calls `load_file()` for the main source.
- `load_file()` enforces no recursive inclusion, opens the file, creates a `gfc_file`/linemap entry, then repeatedly calls `load_line()` until EOF.
- Each loaded line is classified in order:
  - preprocessor directive: `preprocessor_line()` updates file/line mapping,
  - include line: `include_line()` may recurse into `load_file()`,
  - ordinary Fortran source: allocate a `gfc_linebuf`, assign location metadata, append to the global line list, and attach any pending file-change markers.
- When DEC-style continued `INCLUDE` is enabled, `include_stmt()` reparses a stored `gfc_linebuf` chain using the scanner's own character APIs and blanks the consumed source lines after the include is recognized.
- During parsing, consumers move through the line list using `gfc_current_locus`. `gfc_skip_comments()` dispatches to form-specific comment skipping. `gfc_next_char_literal()` is the core logical-character reader:
  - reads raw characters from `next_char()`,
  - suppresses ordinary comments,
  - handles line truncation warnings,
  - merges free-form `&` continuations or fixed-form column-based continuations,
  - preserves OpenMP/OpenACC sentinels when enabled,
  - emits continuation-limit diagnostics.
- `gfc_next_char()` builds on `gfc_next_char_literal()` by lowercasing and, in fixed form, discarding whitespace. Higher layers use this for token matching, while string parsing uses the literal variant.
- Recovery and probing helpers (`gfc_error_recovery()`, `gfc_gobble_whitespace()`, peeking functions) allow parsers to skip malformed statements, diagnose tabs and invalid bytes once per location, and backtrack safely.
- Debug integration is deferred until line buffers exist: `add_file_change()` records enter/leave events, `report_file_change()` emits them through `debug_hooks`, and `gfc_start_source_files()` / `gfc_end_source_files()` bracket the main source.

## Dependencies
- GCC front end infrastructure: `gfortran.h`, `options.h`, `debug.h`, `diagnostic-core.h`, `toplev.h`, `cpp.h`, and linemap/debug-hook globals accessed through those headers.
- Memory and utility helpers such as `XNEWVEC`, `XCNEW`, `XRESIZEVEC`, `xstrdup`, `xstrerror`, and `gcc_assert`.
- File and OS primitives: `FILE`, `getc`, `fclose`, `stat`, `S_ISDIR`, `S_ISREG`, directory-separator and absolute-path helpers.
- Preprocessor integration hooks: `gfc_cpp_enabled()`, `gfc_cpp_preprocess()`, `gfc_cpp_temporary_file()`, `gfc_cpp_preprocess_only()`, `gfc_cpp_add_include_path()`, `gfc_cpp_add_dep()`, and `gfc_cpp_makedep()`.
- Diagnostic and standards machinery: `gfc_warning_now`, `gfc_warning`, `gfc_error_now`, `gfc_fatal_error`, `fatal_error`, `pedantic`, and option flags such as `warn_tabs`, `warn_ampersand`, and `warn_line_truncation`.

## Integration Points
- Parser and matcher code consume `gfc_next_char*`, `gfc_peek_*`, `gfc_skip_comments()`, `gfc_gobble_whitespace()`, `gfc_at_bol()`, `gfc_at_eol()`, `gfc_at_eof()`, and `gfc_advance_line()` to drive syntax recognition.
- Include-path setup is fed from option processing via `gfc_add_include_path()` and later validated by `gfc_check_include_dirs()`.
- Libcpp and dependency generation interact through `gfc_open_included_file()` and `preprocessor_line()`, allowing scanner-managed line maps to match preprocessed source.
- Debug-info emission uses `debug_hooks->start_source_file`, `end_source_file`, `define`, and `undef`, making scanner order critical for accurate nested include attribution.
- Source filename canonicalization for preprocessed input is exposed through `gfc_read_orig_filename()`, which extracts original file names and source working directory from initial `# 1` markers before the main load begins.

## Risks
- The scanner is heavily stateful and global. Any caller that assumes reentrancy or tries to scan multiple inputs concurrently would race on `gfc_current_locus`, file stacks, continuation flags, and include-path lists.
- `preprocessor_line()` intentionally leaks replaced filename strings because linemap consumers may still hold prior pointers. That avoids dangling references but creates unbounded growth for many filename remaps.
- Continuation handling mixes syntax, diagnostics, and OpenMP/OpenACC conditional-compilation semantics in one routine. Small edits around `gfc_next_char_literal()` can easily regress comment handling or directive continuation rules.
- `load_file()` recursively descends includes. Deep or adversarial include trees can stress stack depth and memory because the entire source graph is retained in memory.
- Line truncation and tab logic are form-sensitive and option-sensitive. Incorrect changes can suppress required diagnostics or mis-tokenize fixed-form source by altering column alignment.
- `include_line()` and `include_stmt()` are deliberately permissive to avoid rejecting valid assignments like `include = 5`; that ambiguity makes the include-detection path fragile around dialect extensions.

## Test/Build Signals
- Direct signals are embedded as warnings and fatal paths rather than explicit unit tests in this file:
  - missing or invalid include directories,
  - recursive include detection,
  - non-regular included files,
  - illegal preprocessor directives,
  - line truncation,
  - tab usage in source columns,
  - invalid characters,
  - continuation-count limit exceedance,
  - mismatched OpenMP/OpenACC continuation sentinels.
- Build-time behavior depends strongly on flags such as `-cpp`, `-g3`, `-fopenmp`, `-fopenacc`, `-ffixed-line-length-*`, `-ffree-line-length-*`, `-fpad-source`, and `-fdec-include`; any validation should vary those options because they change both parsing and emitted diagnostics.
- The presence of `debug_hooks`, linemap updates, and dependency-generation callbacks means integration testing should verify not only successful parsing but also source location fidelity across includes and preprocessed input.
