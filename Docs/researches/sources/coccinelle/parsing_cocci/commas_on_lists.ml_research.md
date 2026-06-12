# Research: sources/coccinelle/parsing_cocci/commas_on_lists.ml

## Purpose
`commas_on_lists.ml` normalizes parser-side lists that allow an optional trailing comma by inserting one when needed. The goal is to make later adjacency computation and unparsing behave consistently.

## Important APIs/Data Structures
The exported API is `process`. Internal helpers are the generic `add_comma`, specialized `add_enum_decl_comma` and `add_init_comma`, and two visitor hooks `base_typeC` and `initialiser`. The relevant parser structures are `Ast0.EnumDef`, `Ast0.InitList`, enum-declaration lists, initializer lists, and comma marker nodes like `EnumComma` and `IComma`.

## Control Flow
`process` builds a rebuilder visitor over the parser AST. When it sees an enum definition or initializer list, it inspects the last item in the corresponding dotted list; if the tail is not already a comma marker, it appends one using minus or neutral mcode depending on the last element’s modification kind. Other nodes are traversed unchanged.

## Dependencies
The module depends on `Ast0_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`. It has no direct dependency on `Ast_cocci` because the normalization happens before semantic lowering.

## Integration Points
This pass should run before adjacency-sensitive stages, which the comment explicitly says includes later formatting in `unparse_c.ml`. Within the listed subset, it clearly belongs before `ast0toast`, because it rewrites `Ast0` lists in place.

## Risks
The pass makes a targeted formatting-oriented change that could still affect matching semantics if downstream code distinguishes explicit versus synthesized trailing commas. The comment also notes uncertainty about the all-dots list case, so that edge behavior is intentionally conservative rather than formally justified.

## Test/Build Signals
The file’s comments provide strong behavioral guidance: tests should cover enum and initializer lists with and without existing trailing commas, minus-modified trailing elements, and pure-dots lists. Build impact is low because the module matches only a small set of parser variants.
