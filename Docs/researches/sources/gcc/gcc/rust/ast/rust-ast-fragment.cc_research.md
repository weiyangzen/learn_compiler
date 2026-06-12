# Research: sources/gcc/gcc/rust/ast/rust-ast-fragment.cc

## Purpose
`rust-ast-fragment.cc` implements `AST::Fragment`, the macro-expansion carrier for “a piece of AST plus its tokens.” It gives the Rust frontend a way to represent expansion results that may be a full list of nodes, a single expression/type/pattern, or an error.

## Important APIs/data structures
The implemented API covers copy construction and copy assignment, `create_error`, `create_empty`, constructors for complete fragments from `std::vector<SingleASTNode>` plus either a token vector or a single token, accessors `get_nodes`, `get_tokens`, `get_kind`, predicates `is_error`, `should_expand`, `is_expression_fragment`, `is_type_fragment`, `is_pattern_fragment`, extractors `take_expression_fragment`, `take_type_fragment`, `take_pattern_fragment`, and traversal via `accept_vis(ASTVisitor&)`. Internal helpers `is_single_fragment`, `is_single_fragment_of_kind`, and `assert_single_fragment` enforce shape assumptions.

## Control flow
Copy assignment deep-copies the fragment: node wrappers are copied by value and tokens are cloned with `clone_token()`. Extraction methods first call `assert_single_fragment(expected)` and then move the owned node out of `nodes[0]`. `accept_vis` simply forwards each contained `SingleASTNode` into a visitor. `assert_single_fragment` uses a small map from `SingleASTNode::Kind` to human-readable names, reports errors with `rust_error_at`, and finally aborts with `rust_assert` if the requested fragment operation is invalid.

## Dependencies
The file directly includes only `rust-ast-fragment.h`, but the implementation depends on `SingleASTNode`, `ASTVisitor`, token cloning APIs, `rust_error_at`, `rust_assert`, `UNDEF_LOCATION`, and standard containers such as `std::map` brought in transitively.

## Integration points
`Fragment` is explicitly designed for macro transcription. It integrates with AST visitors through `accept_vis`, with token-preserving workflows through `get_tokens()`, and with macro callers that need a single typed result through the `take_*_fragment` helpers. The copy semantics are important because macro expansion code often needs to pass fragments around by value without losing ownership invariants.

## Risks
The implementation assumes callers respect fragment shape. Invalid extraction still indexes `nodes[0]` after recording an error path, relying on `rust_assert(!fail)` to terminate before misuse progresses; in a non-asserting build that would be more fragile. Error fragments and empty complete fragments are both zero-node cases, so callers must check `kind` and not infer meaning from emptiness alone. Copying clones every token, which can be expensive for large expansions.

## Test/build signals
The file includes explicit error reporting and assertions around invalid fragment operations, which is a meaningful runtime safety signal. There are no direct tests here, so confidence comes from macro-expansion code successfully compiling and from visitor/token APIs staying compatible with the fragment wrapper.
