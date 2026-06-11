# Research: sources/binutils-gdb/gdb/macroexp.h

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/macroexp.h`
- Purpose: public interface for macro expansion utilities.
- Important symbols: `macro_expand`, `macro_expand_once`, `macro_expand_next`, `macro_is_whitespace`, `macro_is_identifier_nondigit`, `macro_is_digit`, `macro_stringify`.
- Dependencies: relies on `macro_scope` and GDB smart-pointer utilities.
- Integration role: shared API between CLI command code and any parser/evaluator needing macro expansion.
- Risks: header promises `macro_expand_once`, but implementation currently raises an error.
- Study notes: `macro_expand_next` exists specifically for token-by-token parser integration, not just CLI display.
