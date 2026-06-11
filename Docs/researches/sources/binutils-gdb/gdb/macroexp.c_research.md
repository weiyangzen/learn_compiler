# Research: sources/binutils-gdb/gdb/macroexp.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/macroexp.c`
- Purpose: implementation of C/C++ preprocessor-style macro tokenization, substitution, stringification, splicing protection, and recursive expansion.
- Important symbols: `shared_macro_buffer`, `growable_macro_buffer`, `get_token` and token-class helpers, `append_tokens_without_splicing`, `stringify`, `gather_arguments`, `substitute_args`, `expand`, `maybe_expand`, `scan`, `macro_expand`, `macro_expand_next`.
- Tokenization: recognizes comments, identifiers, pp-numbers, character/string literals, and punctuators using standalone scanners; token buffers track `last_token` and identifier status.
- Expansion engine: supports object-like and function-like macros, variadic macros, GNU comma-elision around `## __VA_ARGS__`, and `__VA_OPT__`; recursively rescans replacement lists while preventing immediate re-expansion loops via `macro_name_list`.
- Output safety: `append_tokens_without_splicing` reparses concatenation boundaries and inserts spaces when needed to avoid accidental token merging.
- Dependencies: `macrotab`, `macroscope`, `c-lang.h` escape parsing, GDB allocation helpers.
- Integration role: backend used by CLI macro commands and by parser-oriented `macro_expand_next`.
- Risks: `macro_expand_once` is stubbed with an error despite public declaration and CLI exposure; behavior is intentionally C-preprocessor-like but hand-rolled, so edge-case compatibility depends on these scanners.
- Study notes: the most important control flow is `scan -> maybe_expand -> expand -> substitute_args -> scan`; token-splice avoidance is a distinctive implementation detail.
