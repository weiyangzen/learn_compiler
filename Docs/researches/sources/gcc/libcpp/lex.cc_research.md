# Research: sources/gcc/libcpp/lex.cc

## Purpose
`lex.cc` is the preprocessing lexer for `libcpp`. It turns cleaned input buffers into `cpp_token` streams, handles comments, numbers, identifiers, strings, directive-sensitive tokenization, module-control-line recognition, token spelling/output, and the internal permanent-buffer allocator used by token text and transient lexer storage.

## Important APIs/data structures
- `_cpp_init_lexer()`: one-time lexer setup, mainly selecting the best line-scanning implementation for the host CPU.
- `_cpp_clean_line(cpp_reader *)`: translation-phase cleanup for one logical line, collapsing escaped newlines, optionally converting trigraphs, and recording line notes for diagnostics.
- `_cpp_process_line_notes(cpp_reader *, int)`: replays trigraph, whitespace, and escaped-newline notes into diagnostics and line-map updates.
- `_cpp_get_fresh_line(cpp_reader *)` / `get_fresh_line_impl<>`: fetches the next logical line or advances/pops buffers at EOF.
- `_cpp_lex_direct(cpp_reader *)`: raw tokenization engine for one token from the current buffer.
- `_cpp_lex_token(cpp_reader *)`: higher-level token fetch that wraps lookahead, directive handling, skipping, module-directive detection, and line-change callbacks.
- `cpp_peek_token(cpp_reader *, int)`: non-destructive lookahead across contexts and live lexing.
- `cpp_spell_token`, `cpp_token_as_text`, `cpp_output_token`, `cpp_output_line`, `cpp_output_line_to_string`: token spelling/output helpers used by diagnostics and directive replay.
- `_cpp_get_buff`, `_cpp_release_buff`, `_cpp_extend_buff`, `_cpp_commit_buff`, `_cpp_unaligned_alloc`, `_cpp_aligned_alloc`: reusable allocation subsystem colocated in this file.
- Key internal helpers: `skip_line_comment`, `_cpp_skip_block_comment`, `skip_whitespace`, `lex_identifier`, `lex_number`, `lex_string`, `lex_raw_string`, `identifier_diagnostics_on_lex`, `warn_about_normalization`.

## Control flow
The tokenization pipeline is layered:

1. Input buffers arrive from the file subsystem with a guaranteed trailing newline.
2. `_cpp_get_fresh_line` calls `_cpp_clean_line` when `buffer->need_line` is set and there is unread physical input. `_cpp_clean_line` uses an architecture-specific `search_line_fast` implementation to scan for newline, backslash, carriage return, and `?`, then falls back to a slow path only when escapes/trigraphs require rewriting.
3. `_cpp_lex_direct` consumes one token from the cleaned logical line. It handles whitespace, line transitions, numeric lexing, identifiers, strings/raw strings, comments, operators/punctuators, digraphs, UTF-8/UCN validation, and location-range creation.
4. `_cpp_lex_token` wraps `_cpp_lex_direct` with policy: consume backed-up lookaheads first, detect directives at beginning of line, dispatch `_cpp_handle_directive`, recognize module control-lines via `cpp_maybe_module_directive`, suppress tokens while skipping failed conditionals, and notify `cb.line_change`.
5. Clients either call the public token APIs elsewhere in `libcpp`, or use helpers such as `cpp_peek_token`, `cpp_output_line`, and `cpp_directive_only_process`.

Several subflows are especially important:
- Comment handling merges lexical consumption with diagnostics, including nested-comment warnings, fallthrough-comment detection, bidi warnings, and invalid UTF-8 reporting.
- Identifier lexing supports ASCII fast paths, then extended identifiers through `_cpp_valid_utf8`, `_cpp_valid_ucn`, `_cpp_interpret_identifier`, and normalization tracking.
- Module directive handling temporarily enters deferred pragma-like mode so `export module`, `import`, and `__import` lines are tokenized with directive semantics before normal macro expansion.
- Token output/spelling converts UTF-8 identifiers back to UCN spellings when required for diagnostics or textual reproduction.

## Dependencies
- Private `libcpp` state from `internal.h` and public token definitions from `cpplib.h`.
- Directive engine: `_cpp_handle_directive`, `_cpp_do__Pragma`, pragma save/restore helpers.
- Charset/Unicode helpers: `_cpp_valid_utf8`, `_cpp_valid_ucn`, `_cpp_interpret_identifier`, bidi helpers in the same file, and encoding diagnostics.
- File/buffer stack logic: `_cpp_pop_buffer`, line maps, buffer-stack invariants established by `files.cc`.
- Option and special-node setup from `init.cc`, especially named operators and module node tables.
- Hash tables and identifier interning via `cpp_lookup`, `ht_lookup_with_hash`, and `cpp_hashnode`.
- Traditional-mode and macro-expansion code through shared token/context structures.

## Integration points
- `init.cc` calls `_cpp_init_lexer` once and relies on `_cpp_lex_direct` for preprocessed-file line-marker recovery.
- Most clients indirectly consume this file through public token retrieval APIs built on `_cpp_lex_token`.
- Directive processing depends on `_cpp_lex_token` surfacing `CPP_HASH` at beginning of logical lines and on `_cpp_lex_direct` producing `CPP_PRAGMA_EOL` in deferred-pragmas/module mode.
- Diagnostics depend on this file’s location-range logic and token spelling helpers.
- Memory allocated for token spellings and temporary lexer artifacts is tied to the reader lifetime through the `_cpp_buff` helpers defined here.

## Risks
- `_cpp_lex_direct` is a very large switch-based state machine; small edits can affect token classification, whitespace flags, and source locations simultaneously.
- Correctness depends on subtle contracts with cleaned-line notes, buffer sentinels, and line-map increments. Breaking any of those can cause mislocated diagnostics or cross-line token corruption.
- Architecture-specific fast scanners (`SSSE3`, `SSE2`, AltiVec, NEON, generic word-at-a-time) optimize the hottest path but widen the platform-specific regression surface.
- UTF-8, bidi, normalization, raw-string, and module-directive handling are all interleaved with core lexing rather than isolated passes, so changes are easy to under-test.
- The internal allocation helpers are performance-sensitive and reused broadly; misuse can invalidate token text lifetime assumptions.

## Test/build signals
- Build-time dispatch and `static_assert` checks guard CPU-specific scanners and host-character assumptions.
- Checked builds exercise invariants with `gcc_checking_assert` and abort paths in impossible token-context states.
- Many warnings are option-gated (`-Wtrigraphs`, `-Wleading-whitespace`, `-Winvalid-utf8`, bidi warnings, normalization warnings), so option-matrix tests are necessary to cover behavior.
- `cpp_directive_only_process` provides an alternate lightweight scanning path, implying separate integration coverage for directives-only preprocessing.
- No standalone tests are embedded here; the strongest signals are successful preprocessing across language modes, correct diagnostics/locations, and stable token round-tripping through the output helpers.
