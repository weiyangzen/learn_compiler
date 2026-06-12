# Research: sources/gcc/libcpp/init.cc

## Purpose
`init.cc` owns `libcpp` startup, per-reader construction/destruction, post-option normalization, builtin macro/operator registration, and main-file setup/teardown. It is the bridge between a configured `cpp_reader` object and the rest of the preprocessor pipeline.

## Important APIs/data structures
- `cpp_set_lang(cpp_reader *, enum c_lang)`: copies language capability bits from the static `lang_defaults[]` table into `pfile->opts`.
- `cpp_create_reader(...)`: allocates and initializes a `cpp_reader`, token runs, permanent buffers, file machinery, hash tables, and default options.
- `cpp_destroy(cpp_reader *)`: releases buffers, contexts, token runs, comments, macro save stacks, file/hash/iconv state, and the reader itself.
- `cpp_post_options(cpp_reader *)`: runs `sanity_checks`, applies `post_options`, and marks named operators in the identifier table.
- `cpp_read_main_file(cpp_reader *, const char *, bool)`: resolves the main file, pushes it onto the buffer stack, and for preprocessed input optionally reconstructs the original filename/directory via leading line markers.
- `cpp_finish(cpp_reader *, FILE *, FILE *)`: final cleanup phase for a preprocessing run, including unused-macro diagnostics and dependency emission.
- `lang_flags` and `lang_defaults[]`: central capability matrix for GNU C, ISO C, GNU C++, ISO C++, and assembler modes.
- `builtin_array[]` and `operator_array[]`: declarative tables for special builtin macros and C++ named operators.

## Control flow
The normal lifecycle is:

1. `cpp_create_reader` calls `init_library` once per process.
2. `init_library` initializes lexer globals through `_cpp_init_lexer`, prepares the trigraph map, and sets up localization when enabled.
3. `cpp_create_reader` fills default options, initializes token storage, allocators, line-map pointer, file subsystem, and identifier tables.
4. After caller-supplied options are loaded, `cpp_post_options` validates option/target assumptions and derives secondary state such as named-operator table flags and module keyword nodes.
5. `cpp_read_main_file` resolves and stacks the initial file with `_cpp_find_file` and `_cpp_stack_file`. For preprocessed sources it peeks the first `# 0`/`# 1` markers with `_cpp_lex_direct` and `_cpp_handle_directive` to recover original filename and working directory metadata.
6. During shutdown, `cpp_finish` drains the final buffer stack and writes dependency outputs; `cpp_destroy` then releases reader-owned memory.

Two smaller control-flow pockets matter:
- `cpp_init_special_builtins` and `cpp_init_builtins` selectively materialize builtin macros depending on language mode, hosted/freestanding status, and callback availability such as `cb.has_attribute`.
- `post_options` mutates options for special modes, notably disabling expansion during preprocessed rescans and registering module-directive spellings in `spec_nodes`.

## Dependencies
- Local headers: `cpplib.h`, `internal.h`, `mkdeps.h`.
- File/search subsystem: `_cpp_init_files`, `_cpp_cleanup_files`, `_cpp_find_file`, `_cpp_stack_file`, `search_path_head`, `_cpp_report_missing_guards`.
- Lexer/directive subsystem: `_cpp_init_lexer`, `_cpp_lex_direct`, `_cpp_handle_directive`, `_cpp_backup_tokens`, `_cpp_do_file_change`.
- Identifier/macro subsystem: `_cpp_init_hashtable`, `_cpp_destroy_hashtable`, `cpp_lookup`, `_cpp_define_builtin`.
- Buffer/token infrastructure from `lex.cc`: `_cpp_init_tokenrun`, `_cpp_get_buff`.
- Charset support: `_cpp_default_encoding`, `_cpp_destroy_iconv`.
- Diagnostics/linemap support: `linemap_*`, `cpp_error`, `cpp_warn`, `gcc_checking_assert`.
- Dependency writer: `mkdeps`, `deps_add_default_target`, `deps_write`, `deps_write_p1689r5`.

## Integration points
- Front ends create and own a `cpp_reader` through `cpp_create_reader`, then drive tokenization elsewhere.
- The file stack produced by `cpp_read_main_file` is consumed by `lex.cc` token acquisition.
- `spec_nodes.n_modules` created in `post_options` is consumed by `lex.cc` module-directive recognition.
- Builtin identifiers and named operators inserted here shape macro expansion, `#if` expression parsing, and token spelling logic across the library.
- Dependency streams passed to `cpp_finish` connect preprocessing to build graph generation.
- The preprocessed-file filename/directory recovery path emits file-change and directory callbacks that downstream front ends must tolerate early in initialization.

## Risks
- `lang_defaults[]` is a dense positional table; adding a flag or language variant requires keeping the bit ordering and all rows aligned.
- `cpp_create_reader` sets many defaults imperatively; partial changes can create subtle behavior drift between modes.
- `read_original_filename` and `read_original_directory` deliberately parse only very specific line-marker shapes. Slight format divergence in preprocessed input can silently disable filename/directory reconstruction.
- `cpp_finish` intentionally leaves buffer-pop behavior to a final drain because lexing expects repeatable trailing `CPP_EOF`; changing this contract can break callers that over-read tokens.
- Builtin macro version constants for in-progress standards are hardcoded placeholders, e.g. C++26 using `202400L`, which can become stale.

## Test/build signals
- `CHECKING_P` enables `sanity_checks`, giving compile/runtime validation of arithmetic-width assumptions.
- The file uses `gcc_checking_assert` in preprocessed-file recovery paths, so checked builds exercise structural invariants.
- Build-time feature macros (`ENABLE_NLS`, `ENABLE_CANONICAL_SYSTEM_HEADERS`, designated initializer support) alter initialization behavior.
- No standalone tests live in this file; confidence comes from integration paths: reader construction, preprocessing of real files, dependency generation, and preprocessed-input replay.
