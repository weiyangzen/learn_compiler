# Research: sources/gcc/gcc/gengtype-state.cc

## Purpose
`gengtype-state.cc` serializes and deserializes gengtype's internal type database to a persistent Lisp-like state file, primarily to support plugin-mode operation and reuse of previously scanned GTY metadata.

## Important APIs/Data Structures
- `type_lineloc`: maps certain `type_p` kinds to a source `fileloc`.
- Tokenization for the state-file reader:
  - `enum state_token_en`
  - `struct state_ident_st`
  - `struct state_token_st`
  - globals `state_token`, `state_file`, `state_path`, `state_line`, `state_bol`
  - `state_ident_by_name`, `read_a_state_token`, `peek_state_token`, `next_state_tokens`
- Writer infrastructure:
  - `class s_expr_writer`
  - `class state_writer`
  - many `state_writer::write_state_*` methods for options, types, pairs, files, languages, typedefs, structures, variables, and versioning
  - public entry point `write_state(const char *state_path)`
- Reader infrastructure:
  - `read_state_version`, `read_state_srcdir`, `read_state_languages`, `read_state_files_list`
  - `read_state_type`, `read_state_pair`, `read_state_options`, `read_state_fields`
  - `read_state_typedefs`, `read_state_structures`, `read_state_variables`, `read_state_trailer`
  - public entry point `read_state(const char *path)`
- Validation helpers:
  - `fatal_reading_state`
  - `fatal_reading_state_printf`
  - `state_seen_types` hash table with `hash_type_number` / `equals_type_number`

## Control Flow
`write_state` is the only write-side entry point. It creates a unique temporary file, writes a fixed banner and human-readable comments, instantiates `state_writer`, and emits version, source-directory, language, file-list, structure, typedef, variable, and trailer s-expressions. The file is written atomically through a temporary path and then renamed, avoiding partially written state on interruption.

`read_state` is the read-side entry point. It opens the state file, initializes hash tables for seen types and interned identifiers, then reads the serialized sections in strict order: version, srcdir, languages, files list, structures, typedefs, variables, trailer. The custom lexer turns the file into a small lookahead queue of numbers, strings, names, and parentheses; parser routines consume those tokens and reconstruct gengtype's internal linked structures. Many sections record expected counts up front, and the reader cross-checks actual counts while rebuilding lists.

## Dependencies
- Conditional host-generator include logic: `config.h` or `bconfig.h`.
- Runtime headers: `system.h`, `errors.h`, `version.h`, `obstack.h`, `gengtype.h`.
- Depends on gengtype globals and constructors for `type_p`, `pair_p`, `options_p`, `input_file`, file-name tables, language arrays, `srcdir`, `typedefs`, `structures`, `variables`, and `verbosity_level`.

## Integration Points
- Provides persistence for the data model built by `gengtype-lex.l` and `gengtype-parse.cc`.
- Serialized sections mirror core gengtype collections: source files, languages, structures, typedefs, variables, and per-type metadata.
- Version checking ties the state file to the current GCC/gengtype build, preventing reuse across incompatible schema changes.
- File-location handling integrates with `srcdir` and `input_file_by_name` so deserialized locations reconnect to the current build's file tables.

## Risks
- The file format is tightly coupled to this exact implementation; comments explicitly say read errors usually mean either a bug here or a state file from a different GCC/gengtype version.
- Reader/writer synchronization is manual and extensive. Any schema change requires matching edits on both sides.
- The custom lexer/parser is strict and fatal on format deviations; corrupted state files abort the process rather than degrading gracefully.
- Type reconstruction depends on state numbering and hash-table deduplication, so subtle ordering or numbering bugs can corrupt shared-type identity.

## Test/Build Signals
- Strong built-in validation: version mismatch, count mismatch, malformed syntax, I/O errors, and missing sections all trigger fatal diagnostics with file/line/column where possible.
- Successful write path is signaled by complete temporary-file creation and rename; successful read path reports byte counts when verbosity is enabled.
- Round-trip testing is the main quality signal: serialize gengtype state, read it back, and verify downstream code generation behaves identically.
