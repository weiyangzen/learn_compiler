# Research: sources/coccinelle/parsing_c/visitor_c.mli

## Purpose
This interface file defines the public traversal contract for the C AST visitor layer. It publishes both the side-effecting visitor API and the structural rewriting API so other modules can build analyses and AST rewrites without depending on `visitor_c.ml` internals.

## Important APIs/Data Structures
- `type visitor_c`: public hook record for read-only traversal.
- `default_visitor_c`: baseline visitor value used as the extension point.
- Read-only traversal entry points: `vk_expr`, `vk_statement`, `vk_type`, `vk_decl`, `vk_toplevel`, `vk_program`, `vk_node`, and many list/splitted-node helpers.
- `type 'a inout = 'a -> 'a` and `type visitor_c_s`: public hook record for structural rewrites.
- Rewriting entry points: `vk_expr_s`, `vk_statement_s`, `vk_type_s`, `vk_decl_s`, `vk_program_s`, `vk_node_s`, and corresponding helpers.

## Control Flow
- The interface exposes a hook-first traversal model: callers provide a visitor record, then invoke `vk_*` on the desired root node.
- The exported helper set shows the intended granularity: top-level nodes, statements, declarations, arguments, attributes, split token lists, and CFG nodes can all be traversed independently.
- The mirrored `_s` API indicates that rewrite passes follow the same traversal shape as analysis passes.

## Dependencies
- `Ast_c`: nearly every public type comes from the C AST.
- `Control_flow_c`: the CFG node hook and traversal entry points expose CFG integration.
- `Common.either`, `wrap`, `wrap2`, and `il` types appear in split-list helpers, so callers must use the same common parsing abstractions.

## Integration Points
- Any parser, refactoring, or analysis code that needs a uniform walk over C AST nodes should depend on this interface rather than duplicating recursion.
- The numerous `vk_*_splitted` functions integrate with parser data structures that preserve separator layout or preprocessor-aware split lists.
- The interface is the compatibility boundary for external passes; changing it would ripple through many modules.

## Risks
- The interface is broad and tightly typed. Small AST representation changes can force widespread signature churn.
- Because both read-only and rewriting APIs are exposed, feature additions often require parallel updates in two public surfaces.
- The abundance of specialized helpers can tempt callers to rely on traversal details that may be difficult to evolve later.

## Test/Build Signals
- The `.mli` is a build gate: the implementation must satisfy all declared values and types.
- Downstream compilation is the practical regression signal; missing exports or type drift will fail quickly.
- No standalone tests are declared here, so interface stability is enforced primarily through OCaml type-checking.

