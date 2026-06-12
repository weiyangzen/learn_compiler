# Research: sources/coccinelle/parsing_c/visitor_c.ml

## Purpose
This module implements the primary traversal framework for the C AST and related control-flow graph nodes used by Coccinelle's C parser layer. It provides two visitor styles: a side-effecting visitor (`visitor_c`) for analysis passes and a structural rewriting visitor (`visitor_c_s`) for AST-to-AST transformations.

## Important APIs/Data Structures
- `type visitor_c`: record of continuation-style hooks such as `kexpr`, `kstatement`, `ktype`, `kdecl`, `knode`, and `kinfo`.
- `default_visitor_c`: identity visitor that delegates every hook to the default traversal.
- `vk_*` functions: exported traversal entry points for nearly every AST shape, eg `vk_expr`, `vk_statement`, `vk_type`, `vk_decl`, `vk_toplevel`, `vk_program`, `vk_node`, and helpers for split lists and attributes.
- `type 'a inout = 'a -> 'a` and `type visitor_c_s`: rewriting visitor interface mirroring the read-only visitor but returning transformed nodes.
- `default_visitor_c_s` and `vk_*_s`: default structural rebuild path for the rewriting visitor.

## Control Flow
- The module defines `default_visitor_c` first, then a large mutually recursive family of `vk_*` traversal functions.
- Each `vk_*` function constructs a local continuation `k` that performs the default recursive descent for the current node shape.
- The actual hook invocation is `bigf.k... (k,bigf) node`, so custom visitors can intercept a node, run custom logic, and either stop or resume traversal via `k`.
- The side-effect visitor intentionally skips some metadata paths by default, such as expression type annotations (`(* !!! don't go in _typ !!! *)` in `vk_expr`).
- The second half of the file repeats the same traversal shape for `visitor_c_s`, but each function rebuilds nodes and returns transformed values instead of `unit`.

## Dependencies
- `Common`: logging helpers, option/list utilities, and split-list support.
- `Ast_c`: all C AST node types traversed by the visitor.
- `Control_flow_c` as `F`: CFG node support via `knode` and `vk_node`.
- `Flag_parsing_c`: drives verbose traversal logging wrappers.

## Integration Points
- Analysis passes can start at `vk_program`, `vk_toplevel`, `vk_expr`, or `vk_node` depending on their entry domain.
- Clients customize traversal by overriding selected fields of `default_visitor_c` or `default_visitor_c_s`.
- The `.mli` exposes a stable surface for other parser and analysis modules to reuse the same walk order and recursion conventions.
- CFG-aware code can mix AST and CFG handling in one visitor through `knode`.

## Risks
- The continuation discipline is easy to misuse. The file comment explicitly warns that calling `k` on a child instead of the original toplevel node can skip intermediate traversal steps.
- Visit order is semantic, not token-order; callers must not assume source-order side effects.
- The module is very large and mutually recursive, so adding a new AST constructor requires updating both the side-effect and structural visitor halves to avoid silent coverage gaps.
- Some traversal choices are intentionally partial, eg type annotations on expressions are skipped, which can surprise analyses expecting full metadata coverage.

## Test/Build Signals
- Compile-time signal: `visitor_c.ml` must match the signatures exported by `visitor_c.mli`.
- Build coupling is strong to `Ast_c` and `Control_flow_c`; AST or CFG type changes will typically produce compile failures across many `vk_*` functions.
- There are no local tests in this file; the main confidence signal is exhaustive pattern matching plus successful compilation of downstream visitors.

