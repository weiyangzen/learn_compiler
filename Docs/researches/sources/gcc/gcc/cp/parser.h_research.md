# Research: sources/gcc/gcc/cp/parser.h

## Purpose

`parser.h` declares the core state structures shared by GCC's C++ parser layer: token representation, lexer buffers, tentative-parse context, parser-wide mode flags, and a small exported debug/query surface. The file is the structural contract between the C++ parser implementation in `parser.cc` and the surrounding GCC front-end machinery. It does not implement parsing itself; instead, it defines the mutable state that parsing code threads through as it consumes preprocessed tokens, manages speculative parses, and coordinates deferred semantic work.

## Important APIs and Data Structures

### Token and lexer state

- `tree_check`: wraps a token-associated `tree` value together with deferred access checks and an optional qualifying scope. This is used for tokens whose semantic payload needs more than a bare `tree`.
- `cp_token`: the canonical C++ token object. It stores lexical kind (`cpp_ttype`), optional keyword classification (`rid`), source location, several parser-facing status bits (`implicit_extern_c`, `error_reported`, `purged_p`, `tree_check_p`, `main_source_p`), and a tagged union payload that is either a `tree` or `tree_check*`.
- `cp_lexer`: owns or references an immutable token buffer and tracks the active parse window via `next_token` and `last_token`. It also stores token-save stack state for tentative parsing, debugging and pragma mode flags, and OpenMP attribute-related lexer linkage.
- `cp_token_cache`: a lightweight `[first, last)` token range used to hold stable slices of lexer storage without copying tokens.
- `cp_token_ident`: a plain string/length carrier for token-adjacent identifier text segments.

### Deferred post-processing queues

- `cp_default_arg_entry`: pairs a function declaration with the `current_class_type` active when its default argument or similar deferred item was parsed.
- `cp_unparsed_functions_entry`: batches class-scope items requiring post-processing after class parsing completes:
  - functions with default arguments,
  - functions with out-of-line deferred definitions,
  - non-static data member initializers,
  - noexcept-specifiers,
  - contract attributes.

### Tentative parsing and parser context

- `cp_parser_status_kind`: models speculative parse state as `NO_ERROR`, `ERROR`, or `COMMITTED`.
- `cp_parser_context`: stack node used while parsing tentatively. It captures tentative-parse status, the `object_type` used for member lookup in expressions like `x->y`, and the link to the next context.
- `cp_parser`: the main parser state object. Key fields include:
  - token source: `lexer`,
  - active name-lookup state: `scope`, `object_scope`, `qualifying_scope`,
  - speculative parse stack: `context`,
  - many mode flags controlling grammar interpretation, such as template `>` handling, declaration/default-argument validity, constant-expression rules, statement nesting, linkage/export contexts, type-definition bans, and Objective-C/OpenMP/C++ generic-parameter special cases,
  - deferred work queues: `unparsed_queues`,
  - OpenMP/OpenACC parsing helpers and parser-private state pointers,
  - implicit template parameter tracking for abbreviated/generic function syntax.

### OpenMP/OpenACC helper state

- `cp_omp_declare_simd_data`: accumulates parse-time state for `#pragma omp declare simd` and `declare variant`, including whether an error or function declaration has been seen, cached token ranges, and attribute destinations.
- `cp_oacc_routine_data`: extends the above with `clauses` for `#pragma acc routine`.
- `omp_begin_declare_variant_map_entry`: stores deferred variant registration records tying a variant declaration to its base name and context selector.

### Exported interfaces

The file only exports a narrow API surface:

- `debug (cp_token&)`, `debug (cp_token*)`
- `cp_lexer_debug_tokens (vec<cp_token, va_gc> *)`
- `debug (vec<cp_token, va_gc>&)`, `debug (vec<cp_token, va_gc> *)`
- `cp_debug_parser (FILE *, cp_parser *)`
- `debug (cp_parser&)`, `debug (cp_parser *)`
- `cp_keyword_starts_decl_specifier_p (enum rid keyword)`

These declarations indicate that parser internals are expected to be inspected interactively or during diagnostics, and that declaration-specifier classification is shared outside the parser implementation.

## Control Flow

Although there are no function bodies here, the data layout reveals the parser's main control flow model:

1. Tokens are produced upstream and stored in a `cp_lexer` buffer.
2. Parsing advances through `cp_lexer::next_token`, occasionally saving token positions in `saved_tokens` when grammar ambiguity requires speculation.
3. Speculative parsing pushes `cp_parser_context` nodes onto `cp_parser::context`, records success/error/commit state in `cp_parser_status_kind`, and may rewind by reusing saved token positions.
4. Name lookup is context-sensitive: `scope`, `object_scope`, and `qualifying_scope` are populated while parsing constructs such as `X::Y` or `x->y`, then must be cleared carefully to avoid contaminating later lookups.
5. Parser flags alter interpretation of the same token sequence depending on surrounding grammar. Examples called out in comments include:
   - whether `>` closes a template-id or acts as an operator,
   - whether a statement is inside loops, switches, OpenMP blocks, or `if`,
   - whether constant-expression rules are strict or GNU-relaxed,
   - whether `auto` implies hidden template parameters.
6. Some constructs cannot be finalized immediately. Class-local functions, default arguments, NSDMIs, noexcept-specifiers, contracts, and OpenMP variant mappings are queued in parser-owned vectors for later post-processing after enclosing parsing milestones complete.

## Dependencies

Direct includes show the file depends on:

- `tree.h`: GCC's central IR/tree node definitions, used pervasively through `tree`, `location_t`, GTY annotations, and GC-aware vectors.
- `cp/cp-tree.h`: C++ front-end specific tree and binding-level declarations such as `cp_binding_level`.
- `c-family/c-pragma.h`: shared pragma support needed by OpenMP/OpenACC parser state.

The declarations also depend on GCC-specific infrastructure not defined locally:

- `vec<..., va_gc>` for GC-managed vectors,
- GTY metadata for garbage collection and PCH support,
- lexical enums `cpp_ttype` and `rid`,
- semantic types like `deferred_access_check`.

## Integration Points

- `parser.cc` is the primary implementation consumer. The comment block explicitly marks the debug functions and keyword helper as being defined there.
- The lexer/parser contract integrates with the preprocessor through token kinds and token buffers, but the preprocessor implementation is outside this header.
- Semantic analysis integrates through `tree` payloads, deferred access checks, class-type tracking, and post-processing queues.
- OpenMP/OpenACC parsing hooks are embedded directly in parser state, suggesting tight integration between generic C++ parsing and pragma/directive-specific subparsers.
- Debugging and diagnostics tooling can consume the exported `debug` overloads and `cp_debug_parser`.

## Risks

- `cp_parser` is a large mutable state bag with many boolean mode flags. That increases the chance of state leakage when a parse path forgets to restore or clear a field after a tentative or nested parse.
- Comments explicitly warn that `scope` is not automatically cleared after lookup. Incorrect reset discipline could mis-resolve later names.
- Tentative parsing relies on coordinated management across `cp_lexer::saved_tokens`, lexer cursor positions, and `cp_parser_context::status`. Any mismatch can create hard-to-debug misparses.
- Deferred queues delay semantic work until later phases. Ordering bugs are possible because several vectors promise declaration-order processing.
- Several fields are marked as managed only by specific functions in `parser.cc` and "not used outside that file". That is a soft convention rather than an enforced encapsulation boundary.
- The token payload uses a tagged union keyed by `tree_check_p`; incorrect tag maintenance would produce invalid interpretation of the union contents.

## Test/Build Signals

- This header has a normal include guard `GCC_CP_PARSER_H`, which is a basic build hygiene signal.
- The pervasive `GTY` and `vec<..., va_gc>` usage indicates the file participates in GCC's garbage-collected front-end build pipeline; changes here likely affect generated GC metadata and must remain compatible with GCC's gengtype expectations.
- The only explicit externally visible functions are debug helpers and `cp_keyword_starts_decl_specifier_p`, which are natural focal points for compile/link regressions if declarations drift from `parser.cc`.
- There are no direct tests, assertions, or inline validation helpers in the header. Confidence for changes here would therefore come from front-end build success and parser regression coverage exercised elsewhere in GCC's C++ testsuite.
