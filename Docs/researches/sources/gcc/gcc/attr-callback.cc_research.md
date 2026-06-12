# Research: sources/gcc/gcc/attr-callback.cc

## Purpose

`attr-callback.cc` implements GCC's `callback` function attribute. The attribute describes APIs that accept a function pointer plus argument forwarding rules, allowing callgraph construction and IPA passes to model callback edges more precisely and preserve only callback-related edges that remain semantically useful.

## Important APIs and data structures

- Attribute construction and lookup:
  - `callback_build_attr(unsigned fn_idx, unsigned arg_count, ...)`: builds a `tree` attribute node using 1-based indices.
  - `callback_is_special_cased`, `callback_special_case_attr`: synthesize callback behavior for builtins such as `BUILT_IN_GOMP_TASK`.
  - `callback_edge_callee_has_attr`: predicate for callgraph users.
- Attribute decoding:
  - `callback_get_fn_index`: extracts the callback-function argument position.
  - `callback_fetch_attr_by_edge`: finds the exact attribute instance corresponding to a callback edge's `callback_id`.
  - `callback_get_arg_mapping`: returns caller-argument to callback-parameter mapping, using `-1` for unknown positions.
  - `callback_fetch_fn_position`, `callback_num_args`.
- Validation:
  - `handle_callback_attribute`: `attribute_spec.handler` implementation.
- Callgraph cleanup:
  - `callback_edge_useful_p`: determines whether a callback edge still matters after IPA transformations.
- Helper:
  - `get_nth_list_elem`: retrieves list elements from TREE_CHAIN-based lists.

## Control flow

- Attribute creation:
  - `callback_build_attr` constructs the attribute payload as a tree list where the first element is the callback-function position and following elements are forwarded argument positions.
- Attribute validation:
  - `handle_callback_attribute` rejects non-function declarations.
  - It validates that the callback-function position is a constant, not `CB_UNKNOWN_POS`, and within the enclosing function's parameter list.
  - It ensures the referenced parameter is a pointer to function type.
  - It compares the number of forwarded indices against the callback signature's formal parameter count.
  - For each forwarded argument, it validates integer-constant form, range, and type compatibility between caller argument type and callback parameter type.
  - It rejects duplicate `callback` attributes describing the same callback-function parameter.
- IPA use:
  - When an edge pair is analyzed, `callback_fetch_attr_by_edge` matches the callback edge's `callback_id` against the carrying call's declared attribute.
  - `callback_get_arg_mapping` then decodes the forwarding map for propagation/analysis.
  - `callback_edge_useful_p` keeps edges to clones or ICF-merged callees and allows removal of others.

## Dependencies

- GCC tree and GIMPLE infrastructure: `tree.h`, `gimple.h`, `attribs.h`.
- Callgraph structures: `cgraph.h`, `cgraph_edge`.
- Diagnostics and builtin detection: `diagnostic.h`, `builtins.h`.
- Option/range headers are included, but the direct logic here centers on tree typing, builtins, and callgraph edges.

## Integration points

- `handle_callback_attribute` is meant to be registered in GCC's attribute tables and invoked during attribute parsing.
- The synthetic special case for `BUILT_IN_GOMP_TASK` lets OpenMP task creation participate in callback reasoning even without an explicit source-level attribute.
- IPA/callgraph code can query `callback_edge_callee_has_attr`, `callback_get_arg_mapping`, and `callback_edge_useful_p` to build or trim callback edges.

## Risks

- Indexing is source-facing 1-based but internal analyses use 0-based values after decoding; off-by-one mistakes would corrupt callback mapping.
- Validation uses function types because `DECL_ARGUMENTS` may be unavailable at attribute-parse time; any front-end differences in type construction can affect acceptance.
- `callback_edge_useful_p` currently recognizes only clone and ICF-merge cases. Future passes that redirect callback edges must extend this logic or risk pruning needed edges.
- The special-case builtin list is small and manual, so model coverage depends on keeping it synchronized with GCC's callback-producing builtins.

## Test/build signals

- Rich `error_at` diagnostics for malformed attributes indicate parser/semantic tests are expected.
- `gcc_checking_assert` guards on edge identity and attribute lookup show this file relies on checking builds to catch callgraph inconsistencies.
- The presence of builtin-specific behavior (`BUILT_IN_GOMP_TASK`) implies regression tests should cover both explicit attributes and synthesized special cases.
