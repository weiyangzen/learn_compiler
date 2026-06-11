# Research: sources/bpf-next/tools/verification/rvgen/rvgen/ltl2ba.py

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/ltl2ba.py`
Parses a small LTL language with PLY and builds a Büchi automaton graph for rvgen. Important pieces are `ASTNode`/`GraphNode`, operator classes (`AndOp`, `UntilOp`, `NextOp`, etc.), `parse_ltl()`, and `create_graph()`, which normalize formulas, inline `RULE` subexpressions, and derive node labels/outgoing edges. Dependencies are `ply.lex`, `ply.yacc`, and local `AutomataError`; key risks are right-associative parsing due to `binop : opd ... ltl`, extensive in-place AST mutation, and mutable/hashable nodes living in sets.
