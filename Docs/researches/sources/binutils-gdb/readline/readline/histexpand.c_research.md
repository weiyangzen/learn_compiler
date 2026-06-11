# Research: sources/binutils-gdb/readline/readline/histexpand.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/histexpand.c`
Purpose: implements csh/bash-style history expansion, event lookup, word designators, substitution modifiers, and shell-ish tokenization for the standalone history library. Important symbols/configuration: exported tunables `history_expansion_char`, `history_subst_char`, `history_comment_char`, `history_no_expand_chars`, `history_quotes_inhibit_expansion`, `history_word_delimiters`, `history_inhibit_expansion_function`, and parser state like `search_string/search_match` plus `subst_lhs/subst_rhs`.

Dependencies/integration: calls core history APIs from `history.c`/`histsearch.c` (`history_get`, `current_history`, `history_search`, `history_search_prefix`, `history_arg_extract`, `history_offset`) and multibyte helpers from `mbutil.c`; uses shell quoting helpers from `rlshell.h` and allocator wrappers from `xmalloc.h`. Risks/study notes: this is heavily stateful and not thread-safe, does extensive manual index arithmetic and in-place parsing, and tokenization only approximates shell grammar; multibyte branches add more edge cases around delimiters, quoting, and substitution boundaries.
