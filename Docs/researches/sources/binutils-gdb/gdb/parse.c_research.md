# Research: sources/binutils-gdb/gdb/parse.c

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/parse.c`
Purpose: Core expression parsing driver for GDB. It chooses parse context/language, creates `parser_state`, invokes a language parser, supports completion, symbol/history/register resolution, and provides numeric helper routines.

Important symbols/configuration:
- Debug toggles: `expressiondebug`, `parser_debug`, with `show_*` handlers and `INIT_GDB_FILE (parse)` registration.
- `innermost_block_tracker::update`: narrows lexical context while parsing.
- Completion helpers: `expr_complete_tag::complete`, `parser_state::mark_struct_expression`, `mark_completion_tag`.
- Parser-state utilities: `push_c_string`, `push_symbol`, `push_dollar`, `parse_error`.
- `find_template_name_end`: scans nested C++ template syntax conservatively.
- `parse_exp_in_context`: main parse pipeline; finds context block/pc, picks language, constructs `parser_state`, invokes `lang->parser`, tolerates completion-mode parse exceptions, finalizes expression.
- Public APIs: `parse_exp_1`, `parse_expression`, `parse_expression_with_language`, `parse_expression_for_completion`.
- Numeric helpers: `parse_float`, `fits_in_type` overloads.
- `parser_fprintf`: redirects parser debug output to GDB’s stream layer.

Dependencies:
- Expression IR (`expression`, `expop`), symbol/block/frame/source infrastructure, current language management, target float conversion, completion tracker, minimal symbol lookup, register name mapping.
- Includes `c-exp.h`, but parser dispatch is language-generic through `language_defn::parser`.

Integration role:
- This is the shared frontend glue between language-specific parsers and GDB’s generic expression engine.
- It also centralizes error reporting and completion setup.

Risks:
- Language auto-detection intentionally uses the provided block only, not current frame, which avoids one class of bugs but can surprise callers.
- Completion-mode exception handling returns partial success if any expression ops were emitted; downstream code must tolerate incomplete expressions.
- `push_dollar` multiplexes history, registers, internal vars, regular symbols, and minimal symbols in one path; ordering affects user-visible name resolution.
- `find_template_name_end` is heuristic and intentionally rejects many constructs.

Study notes:
- The key object lifecycle is `parser_state` -> language parser fills operations -> `release()` yields final `expression`.
- Watch how lexical context and current language are managed with scoped restoration; parsing is not purely functional.
