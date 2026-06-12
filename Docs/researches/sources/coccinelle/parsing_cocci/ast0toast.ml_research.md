# Research: sources/coccinelle/parsing_cocci/ast0toast.ml

## Purpose
`ast0toast.ml` is the main lowering pass from the parser-oriented `Ast0_cocci` representation into the richer semantic `Ast_cocci` tree. It converts tokens, wraps nodes with line/free-variable metadata, normalizes rule bodies into `Ast.CocciRule`, and folds parser-side constructs like attached plus code, `when` clauses, and rule-element headers into the final internal AST.

## Important APIs/Data Structures
The exported entry points are `ast0toast`, `ast0toast_toplevel`, and a large set of node-wise converters such as `expression`, `statement`, `typeC`, `declaration`, and `top_level`. Internally, `inline_mcodes` pushes plus/context payloads from structured `Ast0` nodes down into attachable mcodes, `check_allminus` detects all-minus regions needed for type/function-header conversion, and `constraints'`/`constraints` delay constraint conversion until expression conversion is available. The module heavily uses `Ast.wrap`, `Ast.mcode`, `Ast.anything`, and `Ast0` positional/isomorphism metadata.

## Control Flow
The conversion pipeline starts by running `inline_mcodes` over every top-level item so attached replacement text is redistributed before structural conversion. Recursive converters then map each `Ast0` variant to its `Ast` equivalent, preserving line data through `rewrap` and rewriting nested subterms bottom-up. Statement conversion is the most orchestral part: it builds headers like `IfHeader`, `ForHeader`, `FunHeader`, rewrites dotted lists via `process_list`, converts `when` clauses, and uses `check_allminus` plus `convert_allminus_mcodekind` to decide whether function/type context should become `ALLMINUS` minus code. `ast0toast` finishes by packaging the converted top-level list into `Ast.CocciRule`.

## Dependencies
Direct dependencies visible in the file are `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`. It also relies on `Common` helpers, `Flag.track_iso_usage`, and `Pretty_print_cocci` for error reporting when inline attachment invariants fail. Constraint conversion delegates to `Ast.cstr_map`, so this file depends on `ast_cocci` utility APIs as well as its type definitions.

## Integration Points
This module sits between parser/pre-normalization passes on `Ast0_cocci` and later consumers that expect `Ast_cocci.rule`. It consumes shapes created or checked by `comm_assoc`, `commas_on_lists`, and `check_meta`, and its output is later eligible for `cleanup_rules`. The many per-node converters also act as a bridge for code that wants to convert isolated fragments, not only full rules.

## Risks
The file contains multiple explicit `failwith` branches for unsupported or supposedly impossible forms such as mixed mcodes, some iso-only tags, and disjunctive case lines. That means upstream normalization order matters: if earlier passes stop guaranteeing those invariants, this conversion will abort rather than degrade gracefully. The all-minus detection and plus-code inlining are also correctness-sensitive because they affect replacement semantics and final unparsing behavior.

## Test/Build Signals
The file has no inline tests, but its broad exported surface and dense pattern matching indicate it is a central build dependency for semantic patch parsing. Comments call out formatting and replacement invariants, which are strong signals that parser-to-AST regression tests would need to cover nested dots, function headers, attached plus code, and unsupported iso forms. Successful compilation also depends on `Ast0_cocci` and `Ast_cocci` variant definitions staying in lockstep with these matches.
