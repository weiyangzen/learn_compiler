# Research: sources/coccinelle/parsing_cocci/ast_cocci.mli

## Purpose
`ast_cocci.mli` publishes the semantic AST contract for Coccinelle parsing. It defines the complete type vocabulary for semantic patch rules and exposes the helper APIs needed to construct, inspect, traverse, and transform those trees.

## Important APIs/Data Structures
The interface defines wrappers (`'a wrap`, `'a mcode`), modification metadata (`mcodekind`, `befaft`, `replacement`, `dots_bef_aft`), metavariable declarations, all major AST node families, rule/dependency types, and the catch-all `anything` tagging type. Exported helpers include metadata accessors, constructors, stringifiers, `fullType_*` traversal functions, and the `cstr_*` constraint transformation suite. The interface also documents targeted helpers like `typeC_of_fullType_opt`, `ident_of_expression_opt`, and `meta_names_of_fullType`.

## Control Flow
Although this is an interface, it reveals the intended control structure of the module: callers build and rebuild wrapped nodes, inspect metadata via getters, and perform structured transformations through the transformer records instead of hand-rolled recursion. The signatures of `prepare_merge_variables` and `make_meta_*` also show that semantic-rule assembly and script variable preparation are expected consumers.

## Dependencies
The interface depends on `Regexp.regexp` for regex constraints and on no other listed source file directly. In practice, it is the dependency anchor for `ast0toast`, `check_meta`, and `cleanup_rules`, because those modules all consume constructors and helper functions defined here.

## Integration Points
Every module in this subset that manipulates semantic rules integrates through this interface. It sets the shape expected by visitors, cleanup passes, metavariable checkers, and any code emitting or reading semantic-patch constraints. Because it exposes both raw variants and high-level traversals, it supports both exhaustive pattern matching and abstraction-based rewrites.

## Risks
The interface is intentionally wide, which increases API stability pressure. Public exposure of low-level constructors, metadata fields, and generic traversal records means internal representation changes are difficult to hide. The distinction between `typeC` and `fullType`, and between parser-facing and semantic-facing metadata, is subtle enough that callers can easily misuse the wrong level if documentation and tests are weak.

## Test/Build Signals
This interface is a strong build signal because virtually any change forces recompilation of consumers performing pattern matches. The presence of detailed doc comments around transformer semantics and shape-dependent helpers implies prior complexity in this area and suggests tests should verify traversal behavior, not just basic type-checking.
