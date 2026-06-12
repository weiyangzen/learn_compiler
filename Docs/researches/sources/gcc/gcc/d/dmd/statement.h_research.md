# Research: sources/gcc/gcc/d/dmd/statement.h

## Purpose
Defines the D statement AST hierarchy, flow-exit classification, and semantic hooks for normal statements and both inline/GCC asm variants.

## Important APIs/data structures
`BE` classifies block exits, `STMT` classifies concrete statement kinds, and base `Statement` provides syntax copying, break/continue/last/return-shape queries, and typed downcasts. The hierarchy covers control flow, loops, conditionals, switches/cases, try/catch/finally, scope guards, labels/gotos, asm blocks, and import statements. Namespace hooks `statementSemantic`, `asmSemantic`, and `gccAsmSemantic` declare downstream semantic entry points.

## Control flow
Parsing creates concrete statement nodes. Semantic passes later walk them through `statementSemantic` and related asm-specific hooks, filling fields such as resolved labels, goto targets, foreach helper state, try/finally associations, and match variables. Backend code can then query the AST shape and control-flow metadata.

## Dependencies
Depends on `arraytypes.h`, `ast_node.h`, `dsymbol.h`, `visitor.h`, and `tokens.h`, plus forward-declared `Scope`, `Expression`, and several declaration/helper classes.

## Integration points
Strongly coupled to `scope.h` through semantic context, to `visitor.h` through traversal coverage, and to codegen via statement-to-IR hooks referenced in comments and fields like `extra`.

## Risks
This is a large, stateful AST surface where many nodes accumulate semantic annotations after parsing. Fields like `relatedLabeled`, `tryBody`, `lastVar`, `cases`, and `gotos` are easy to leave inconsistent if a transformation rewrites the tree incompletely.

## Test/build signals
Signals include successful statement semantic analysis, correct flow-control diagnostics, valid asm lowering dispatch, and stable backend translation for loops, switches, exceptions, and labels.
