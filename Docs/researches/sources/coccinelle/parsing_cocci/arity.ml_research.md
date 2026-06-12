# Research: sources/coccinelle/parsing_cocci/arity.ml

## Purpose
This module computes and normalizes arity information for the minus slice of `Ast0_cocci` rules. Its main job is to propagate `OPT` versus `NONE` through the semantic-patch AST, wrap terms in `Opt*` constructors when needed, and reject or warn about incompatible arity combinations.

## Important APIs/Data Structures
- `minus_arity : Ast0_cocci.rule -> Ast0_cocci.rule`: exported entry point.
- Core helpers:
- `make_opt`: wraps a rebuilt term in an `Opt*` constructor when target arity is `NONE` but the term's actual arity is `OPT`.
- `all_same`: resolves expected arity across related tokens/subterms, warns on disagreement, and enforces where `OPT` is allowed.
- `mcode2line`, `mcode2arity`, `mcodeassignOp2arity`, `mcodebinaryOp2arity`: extract source-line and arity facts from tokens/operators.
- Large mutually recursive normalizers for every AST0 category: `ident`, `top_expression`, `typeC`, `declaration`, `field`, `initialiser`, `parameterTypeDef`, `statement`, `directive`, `attribute`, `exec_code`, and `top_level`.
- Wrapping constructors such as `Ast0.OptIdent`, `Ast0.OptExp`, `Ast0.OptType`, `Ast0.OptDecl`, `Ast0.OptField`, `Ast0.OptParam`, and similar are central to the transformation.

## Control Flow
- `minus_arity` calls `rule Ast0.NONE`, meaning top-level normalization starts in non-optional mode.
- Each recursive function pattern matches on an AST0 node, determines a local arity from anchor tokens or child nodes, recursively normalizes children under that arity, then conditionally wraps the result in the corresponding `Opt*` constructor.
- Expression handling is representative:
- token-anchored forms like `Assignment`, `Binary`, `Paren`, `SizeOfExpr`, and `Cast` compute a shared arity from operator or delimiter tokens;
- structural forms like `FunCall` and `ArrayAccess` thread the target arity into subterms and argument lists;
- disjunction/conjunction cases add extra validation, eg `OptIdent` can only appear in the last disjunct.
- Statement/declaration/type handling repeats the same scheme for larger constructs, including directives, attributes, `whencode`, and embedded exec code.
- The pass preserves source wraps via `Ast0.rewrap` and only changes arity-oriented constructors and recursively rebuilt children.

## Dependencies
- `Ast0_cocci`: full AST0 shape, info accessors, wrappers, arity markers, and `Opt*` constructors.
- `Ast_cocci`: shared token/operator/count types used inside AST0 nodes.
- `Printf` and plain `failwith`: diagnostics are emitted directly rather than through a richer error abstraction.

## Integration Points
- This is a normalization pass for parsed semantic patches, intended before phases that assume optionality has been made explicit in the tree.
- It depends on line/arity metadata already being present on `mcode` tokens.
- Later matching or transformation stages can inspect `Opt*` constructors instead of recomputing local optionality constraints.

## Risks
- The file is large and heavily hand-written; extending AST0 requires updating many mutually recursive branches.
- Error handling is mixed: some incompatible shapes only print warnings, while others raise `failwith` with source-line information. That means certain malformed inputs continue with degraded semantics.
- Many invariants are positional and line-based. If parser tokenization changes, `all_same` may infer different arities or reject valid constructs.
- Several comments acknowledge incomplete design decisions, eg function-declaration arity handling is not deeply modeled.

## Test/Build Signals
- Compile-time signal: `arity.ml` must satisfy the single exported function in `arity.mli`, but practical correctness depends on exhaustive compatibility with the full `Ast0_cocci` type graph.
- Runtime signals include explicit warnings like `incompatible arity found on line ...` and failures tagged with `cocci line ...`.
- There are no dedicated tests here; confidence comes from semantic-patch parsing/matching phases accepting normalized minus rules.

