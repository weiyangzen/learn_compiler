# Research: sources/gcc/libcpp/internal.h

## Purpose
`internal.h` is the private contract for `libcpp`. It exposes the internal state layout, utility macros, and cross-file function declarations needed by the implementation files, while explicitly remaining outside the public `cpplib` API surface.

## Important APIs/data structures
- `cpp_reader`: the core mutable state object for one preprocessing run. It aggregates buffer stack state, lexer state, token runs, include search structures, callbacks, options, hash tables, allocators, dependency tracking, comments, forced locations, and special nodes.
- `cpp_buffer`: represents one loaded input buffer or include frame, including cleaned-line cursors, notes, file metadata, newline/trigraph processing state, and input charset conversion info.
- `cpp_context` plus `tokenrun`: represent token streams used by macro expansion and lookahead.
- `lexer_state`: compact flags controlling directive mode, skipping, angle-header parsing, deferred pragmas, macro-expansion suppression, argument parsing, and related lexical modes.
- `_cpp_buff`: reusable permanent-storage buffer blocks used for aligned and unaligned allocations.
- `spec_nodes`: pre-resolved identifiers with special meaning, including `defined`, `__VA_ARGS__`, `__VA_OPT__`, boolean literals, and module directive spellings.
- `def_pragma_macro`: saved macro definitions for `push_macro`/`pop_macro`.
- `cpp_embed_params` and `cpp_embed_params_tokens`: working state for `#embed` and `__has_embed`.
- Macros such as `CPP_OPTION`, `CPP_BUFFER`, `CPP_INCREMENT_LINE`, `VALID_SIGN`, `DIGIT_SEP`, `SEEN_EOL`, and identifier/whitespace predicates: these encode common invariants used pervasively across `libcpp`.

## Control flow
This header does not execute logic directly, but it defines the state machine that other files follow:

- Reader lifecycle code in `init.cc` constructs and tears down `cpp_reader` according to this layout.
- Lexing code in `lex.cc` mutates `cpp_buffer`, `lexer_state`, `tokenrun`, and `cpp_context` through the accessor macros and helper declarations here.
- Macro expansion code uses `cpp_context`, `macro_context`, and `_cpp_buff` allocation helpers to push and pop token contexts.
- File inclusion code depends on the buffer stack, include-type enum, and file-search declarations.
- Charset, expression, directive, and traditional-mode subsystems all meet through the shared `cpp_reader` members and the declarations grouped by source module.

The organization of declarations also encodes module boundaries: the header is split into “In macro.cc”, “In files.cc”, “In expr.cc”, “In lex.cc”, and similar blocks, making it the dispatch table for the rest of the library.

## Dependencies
- Public and shared compiler headers: `cpplib.h`, `symtab.h`, `rich-location.h`.
- Optional system charset layer: `iconv.h` behind `HAVE_ICONV`.
- GCC line-map and diagnostic types such as `location_t`, `line_maps`, `source_range`, and `rich_location`.
- The header assumes utility macros and allocators from broader GCC support headers pulled transitively through the public includes.

## Integration points
- Every `libcpp` implementation file includes this header to share the same `cpp_reader` and `cpp_buffer` layout.
- Inline helpers like `_cpp_in_system_header`, `_cpp_in_main_source_file`, and `_cpp_defined_macro_p` are used across modules to preserve common semantics.
- Cross-file entry points declared here let subsystems call into each other without circular implementation dependencies, e.g. `init.cc` calling lexer/file helpers and `lex.cc` calling directive or charset helpers.
- The `encoding_rich_location` subclass integrates `libcpp` diagnostics with GCC’s richer location-reporting framework while forcing escaped output for encoding issues.

## Risks
- `cpp_reader` is a very large shared struct. Field-order changes or ownership misunderstandings can break multiple modules at once.
- Many macros assume a local variable named `pfile` exists, especially character-class and option helpers; that creates hidden coupling in implementation code.
- Inline predicates and macros embed semantic policy, not just syntax. Changing one can alter behavior globally without an obvious call-site diff.
- The header centralizes raw ownership rules for buffers, token runs, contexts, and callback pointers, but most of those rules are conventional rather than type-enforced.
- Because it is a private header with broad reach, churn here has high rebuild cost and high regression surface.

## Test/build signals
- Conditional compilation around `HAVE_ICONV`, designated initializers, `HAVE_SSSE3`, and C++ mode features indicates that multiple build configurations exercise different structure/ABI-adjacent paths.
- Inline utilities and macros rely on checked builds and integration tests rather than isolated unit tests.
- The presence of grouped `extern` declarations by source file is itself a build signal: link-time failures quickly expose drift between declarations and definitions.
- `encoding_rich_location` and line-map declarations show that diagnostic-rich builds are first-class, not optional add-ons.
