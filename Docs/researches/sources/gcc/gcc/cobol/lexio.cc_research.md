# Research: sources/gcc/gcc/cobol/lexio.cc

## Purpose
`lexio.cc` is the COBOL front end's source-reader and pre-lexer normalization pipeline. It maps input files, infers source format, strips/rewrites fixed-format artifacts, applies `COPY` and `REPLACE` directives, manages include/preprocessor filters, and emits a flattened stream for the lexer while preserving file/line context.

## Important APIs/Data Structures
- Source-format helpers: `source_format_t::infer`, `is_fixed_format`, `is_reference_format`, `include_debug`, `set_debug`, `left_margin`, and `right_margin`.
- Line/indicator helpers: `indicated`, `continues_at`, `remove_inline_comment`, `erase_line`, and `filespan_t::tab_check`.
- REPLACE state: global `replace_directives`, `recognize_replacements`, `parse_replace_directive`, `parse_replace_text`, `parse_replace_last_off`, `parse_replace_pairs`, and the supporting `replace_t`, `replacing_term_t`, and `replacing_pair_t` structures.
- COPY/include processing: `parse_copy_directive`, `copy_descr_t`, `include_file_add`, and `preprocess_filter_add`.
- File/buffer management: `mapped_file`, `cdftext::map_file`, `bytespan_t::append`, `buffer_t`, `cdftext::open_input`, `cdftext::open_output`, and `inode_of`.
- Top-level entry points: `cdftext::lex_open`, `cdftext::free_form_reference_format`, `cdftext::process_file`, and `cdftext::segment_line`.

## Control Flow
- `cdftext::lex_open` is the orchestration entry point. It opens the primary file, preprocesses any `-include` files first, normalizes each through `free_form_reference_format`, recursively expands `COPY`/`REPLACE` via `process_file`, optionally echoes the result, and finally runs configured external preprocessor filters through fork/exec.
- `free_form_reference_format` is the first normalization pass. It memory-maps the file, infers fixed/reference/free format, handles `>>` push/pop and source-format directives, strips inline comments, rewrites indicator areas, erases comment/debug/continuation artifacts, and physically merges continued fixed-format lines.
- `process_file` is the recursive flattening pass. It walks normalized lines, parses `COPY` directives, recursively processes copybooks, applies `COPY ... REPLACING`, manages `#FILE PUSH/POP` sentinels for file context, and applies active `REPLACE` directives to each line segment.
- Replacement processing is incremental rather than whole-file substitution. `recognize_replacements` tracks the next pending match for each active directive, while `segment_line` splices original and replacement spans and inserts `#line` directives when newline counts change.
- Regex-driven parsers (`parse_replacing_term`, `parse_replacing_pair`, `parse_replace_pairs`) handle COBOL pseudo-text, words, literals, leading/trailing semantics, numeric terms, and statement termination rules.

## Dependencies
- COBOL front-end infrastructure: `cbldiag.h`, `util.h`, `copybook.h`, and `lexio.h`.
- System facilities: `mmap`, `stat`, `open`, `read`, `write`, `fork`, `execv`, `wait`, file descriptors, and temporary-file creation.
- Regex layer selected by `USE_STD_REGEX` or the fallback `dts.h` implementation.
- External parser/lexer state such as `yy_flex_debug`, `yylloc`, `yylineno`, `cobol_filename()`, source-format/dialect stack helpers, and copybook state.

## Integration Points
- This file sits directly before lexing/parsing. The lexer consumes the transformed stream it emits rather than raw source files.
- Works with copybook management to prevent recursive inclusion and to preserve nested file identity for diagnostics and debugger support.
- Feeds diagnostics through `cbl_message`, `yyerrorvl`, and location updates, so preprocessing errors are reported in compiler-native terms.
- Its file markers and `#line` insertions are key to keeping later parse/diagnostic stages aligned with original source provenance despite aggressive rewriting.

## Risks
- Behavior is highly stateful across global stacks, static caches, mapped buffers, and recursive file processing. Bugs in stack reset or buffer identity checks can leak state across files.
- Regex-based parsing of `REPLACE` and `COPY ... REPLACING` is complex and format-sensitive; unusual whitespace, pseudo-text, or nested constructs are likely regression hotspots.
- The module rewrites buffers in place after memory-mapping files with writable private mappings. That is efficient but makes pointer lifetime and span validity critical.
- Line-number preservation is subtle. Replacement text that changes newline counts triggers compensating `#line` directives; any mismatch can skew all downstream diagnostics.
- External filter execution introduces non-hermetic behavior and runtime failure modes outside the compiler proper, including exec failures, signal exits, and temporary-file handling.

## Test/Build Signals
- The file contains many debug hooks (`yy_flex_debug`, `dbgmsg`, environment-variable gates), indicating maintainers expect to diagnose failures with traced preprocessing runs.
- Assertions and explicit diagnostic emissions show both debug and release behavior matter; tests should cover malformed directives, missing include files, bad filters, and stray indicator characters.
- End-to-end tests should exercise fixed/free/reference format inference, continuation lines, comment forms, `COPY`, `REPLACE`, nested copybooks, `#FILE` context restoration, and external preprocessing.
- The use of actual OS primitives means integration tests need filesystem and process behavior, not just pure in-memory parser checks.
