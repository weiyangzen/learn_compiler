# Research: sources/coccinelle/parsing_c/cpp_analysis_c.ml
## Purpose
Analyzes macro definitions to identify and pre-expand “dangerous” macros whose raw forms interfere with parsing or later analysis, then closes that set upward through macro-call dependencies.

## Important APIs/data structures
- `extract_dangerous_macros` is the exported driver.
- `callgraph_macros` is a macro dependency graph built on `Ograph_simple`, keyed by macro name and storing file/definition lists.
- Key helpers include `build_callgraph_macros`, `check_no_loop_graph`, `slice_of_callgraph_macros`, `macro_expand`, `recurse_expand_macro_topological_order`, `is_dangerous_macro`, and `is_trivial_macro`.

## Control flow
- The module flattens grouped macro definitions, filters trivial ones, and seeds a problematic set via heuristics over parameters, bodies, token kinds, and concatenation/attribute use.
- It builds a call graph from macro-body identifier references, excludes self-referential or cyclic cases from closure, then keeps all ancestors of dangerous macros.
- A sliced dependency graph is expanded in topological leaf-to-root order using token-level macro expansion, and the final result is regrouped by source file.

## Dependencies
- Uses `Common`, `Parser_c`, `Cpp_token_c`, `Token_views_c`, `Parsing_hacks`, and `Ograph_simple`.
- Writes debug `.dot` graphs to `/tmp`, and relies on mutable token views during macro expansion.

## Integration points
- Feeds parser/preprocessor configuration with pre-expanded macro definitions that are safer for later parsing.
- Bridges token-level macro handling (`cpp_token_c`) with higher-level parse heuristics.

## Risks
- Danger heuristics are intentionally approximate; false positives expand more macros than necessary, while false negatives leave problematic macros untouched.
- Multiple definitions for the same macro name are collapsed by picking one with only a warning, which can misrepresent per-file reality.
- Cycle handling is conservative and may skip genuinely important macros that participate in loops.

## Test/build signals
- The small `.mli` surface centers validation on `extract_dangerous_macros`, but behavior depends on real macro corpora.
- Debug graph dumps and printed statistics suggest this module is validated through large-scale parser runs rather than isolated tests.
