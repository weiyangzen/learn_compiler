# Research: sources/coccinelle/parsing_cocci/type_infer.ml

## Purpose
`type_infer.ml` propagates coarse type information through `Ast0_cocci` rules based on declarations and expression structure. The comments frame it as a pragmatic inference pass that mainly supports semantic distinctions needed by isomorphisms and matching.

## Important APIs/data structures
- `type_infer : Ast0_cocci.rule -> unit` is the exported entry point and mutates type annotations in place.
- Local environment keys use `type id = Id of string | Meta of Ast.meta_name`.
- The file defines canonical AST0 type nodes such as `int_type`, `bool_type`, `unknown_type`, `void_type`, `char_type`, and `float_type`.
- `lub_type` and `lub_envs` compute least-upper-bound style merges for types and environments.
- `propagate_types env` builds a `Visitor_ast0` combiner that annotates identifiers, expressions, statements, and case labels.

## Control flow
- `type_infer` seeds the environment with `NULL` as an unknown pointer and runs the propagation combiner over each top-level node.
- `propagate_types` first resolves identifier types from the environment, then infers expression result types by pattern matching on expression constructors.
- `process_decl` extends the environment from declarations, including initialized and uninitialized variables and some special handling for `decltype`.
- `process_statement_list` assumes declarations appear at the front of a statement list, accumulates local bindings, and visits the remaining statements under the extended environment.
- Control-flow guards (`if`, `while`, `do`, `for`, `switch`) trigger `post_bool` or integer defaulting for test expressions and case labels.

## Dependencies
- Uses `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`.
- Calls `Ast0toast.typeC` and `Ast.string_of_fullType` for diagnostics.
- Uses helpers from `Common` and global constants from the AST modules.

## Integration points
- This pass clearly belongs after parsing and before any step that inspects `Ast0.get_type`.
- Boolean-test consumers and type-sensitive isomorphisms rely on these annotations.
- Error paths use source line information from AST0, so this pass expects line data to be available when reporting ill-typed constructs.

## Risks
- The inference is intentionally incomplete and comment-marked with `TODO`/`pad` notes; many cases return `None` or arbitrary first-choice merges.
- Several assumptions are brittle, especially "all declarations are at the beginning of a statement list".
- The code mutates AST0 nodes in place, so reuse of partially inferred trees may produce order-dependent behavior.
- Ill-typed constructs raise `failwith`, which makes inference failures fatal rather than recoverable.

## Test/build signals
- Successful compilation depends on broad AST0 visitor coverage and constructor stability.
- Parser regression inputs that exercise declarations, control-flow tests, pointer arithmetic, and field accesses provide the main indirect behavioral coverage.
