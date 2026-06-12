# Research: sources/coccinelle/parsing_cocci/single_statement.ml

## Purpose
`single_statement.ml` rewrites `Ast0_cocci` rules so statements that sit between SmPL dots are treated as single statements when branch-sensitive rewrites are involved. Its main job is to conservatively add braces metadata around minus/context statements that may be unsafe to match as bare `if`/loop branches.

## Important APIs/data structures
- `single_statement : Ast0_cocci.rule -> Ast0_cocci.rule` is the exported pass entry point.
- Recursive predicates such as `left_ident`, `left_expression`, `left_typeC`, and `left_declaration` inspect whether a term is modified on its left edge.
- `adding_something` and `contains_only_minus` classify whether a statement introduces added or replacement code.
- `add_braces` synthesizes replacement mcode that wraps a statement in `{}` and recomputes line information with `Compute_lines.compute_statement_lines`.
- `statement`, `case_line`, and `statement_dots` recursively rebuild statement trees while setting `Ast0.set_dots_bef_aft`.

## Control flow
- The pass starts at `single_statement`, skips work in `Flag_parsing_cocci.sgrep_mode`, and otherwise maps `top_level` over the whole rule.
- `top_level` only rewrites `NONDECL` and `CODE` top-level forms.
- `statement_dots` tracks whether a statement has dots immediately before or after it.
- `statement` analyzes each statement kind. For branching nodes it recurses into bodies; for leaf statements it may call `do_one` to attach `DroppingBetweenDots` or `AddingBetweenDots` metadata.
- `add_braces` first normalizes the statement through `Iso_pattern.rebuild_mcode None`, then rewrites the underlying minus/context/mixed mcode to include synthetic braces.

## Dependencies
- Uses `Ast0_cocci` and `Ast_cocci` heavily for tree inspection and mcode rewriting.
- Relies on `Visitor_ast0` / `Visitor_ast0_types` to define the `contains_only_minus` combiner.
- Calls `Iso_pattern.rebuild_mcode` and `Compute_lines.compute_statement_lines`.
- Reads the global flag `Flag_parsing_cocci.sgrep_mode`.

## Integration points
- This pass is part of the AST0 preprocessing pipeline before later matching and line-based phases.
- The metadata it sets on statements is consumed by downstream logic that needs to know whether a statement is being added/dropped between dots.
- The recomputed line information suggests later diagnostics and unparsing assume this pass ran before final location-sensitive work.

## Risks
- The file is intentionally conservative; several comments admit approximation, which can produce extra braces in borderline cases.
- `add_braces` fails on `Ast.REPLACEMENT(..., Ast.MANY)`, so `++` replacement forms are unsupported in this path.
- Multiple branches use `failwith "not possible"` for unsupported AST shapes such as `As*` forms, making pipeline ordering important.
- The special handling for minus/context/mixed mcode is easy to desynchronize if `Ast0_cocci` constructors evolve.

## Test/build signals
- No unit tests live in this file, but the nearby parser regression suite in `sources/coccinelle/parsing_cocci/tests/Makefile` exercises the parser output that feeds this transformation pipeline.
- The file depends on successful compilation of `Iso_pattern`, `Compute_lines`, and the AST visitor stack, so interface drift in those modules should be caught at build time.
