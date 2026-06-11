# Research: sources/bpftrace/src/parser.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/parser.h`
Purpose: declares the parser API and all grammar/lexer helper entry points while keeping stateful parsing in one class. Important symbols/configuration: public `parse()`/`parse_expr()`, `SavePoint` for manual rewind, `BinopInfo`, parser cursor state (`input_`, `pos_`, `line_`, `col_`), and the split between root/block/type/expression helper families. Dependencies: AST types/context/pass manager plus standard `optional`, `variant`, and `string_view`. Integration: establishes the parser surface consumed by the parse pass and internal parsing routines used throughout `parser.cpp`. Risks/study notes: the large helper surface reflects how much correctness depends on disciplined state management; `SavePoint` misuse or cursor drift would silently corrupt many grammar paths.
