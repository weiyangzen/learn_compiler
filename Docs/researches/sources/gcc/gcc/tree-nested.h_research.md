# Research: sources/gcc/gcc/tree-nested.h

## Purpose
`tree-nested.h` is the public interface for GCC's nested-function lowering support. It exposes the small helper API needed by other compilation stages and defines the summary object used to remember which callgraph nodes are nested inside which parent function.

## Important APIs/Data Structures
- `build_addr(tree)`: helper for constructing address expressions in the style expected by the lowering code.
- `insert_field_into_struct(tree, tree)`: appends a field to a record type being used as a nonlocal frame.
- `lower_nested_functions(tree)`: main exported lowering entry point for a function and its nested subtree.
- `nested_function_info`: summary object storing `origin`, first nested child `nested`, and sibling link `next_nested`.
- `nested_function_info::{get,get_create,release}`: lifecycle API over the per-function summary table.
- `maybe_record_nested_function(cgraph_node *)`: records lexical nesting while the symbol table is still being constructed.
- `unnest_function(cgraph_node *)`: removes a node from the nested-function lists once lowering has detached it.
- Inline helpers `first_nested_function`, `next_nested_function`, and `nested_function_origin`: traversal helpers over the linked summary structure.

## Control Flow
This header itself contains no pass logic, but it defines the control surface used by the implementation. The expected lifecycle is:
1. Early symtab construction calls `maybe_record_nested_function` to populate `nested_function_info`.
2. Later lowering invokes `lower_nested_functions` on a function decl.
3. As nested functions are detached from lexical structure, `unnest_function` updates the summary.
4. At teardown, `nested_function_info::release` frees the summary store.

The inline traversal helpers imply a parent-to-first-child plus sibling-chain iteration model rather than a vector or CFG-based representation.

## Dependencies
- Uses GCC core tree and callgraph types, especially `tree` and `cgraph_node`.
- Depends on the out-of-line implementation in `tree-nested.cc` for all stateful behavior.

## Integration Points
- Any pass or frontend code that wants to know whether a function has nested children can use the inline traversal helpers from this header.
- The summary object is coupled to GCC's cgraph/symtab lifecycle, so clients must call it only while the underlying `cgraph_node` relationships remain valid.
- The API forms the bridge between generic function processing and the nested-function-specific lowering pass.

## Risks
- The linked-list representation is simple but fragile if callers assume presence of summary data; `next_nested_function` assumes a valid summary for the node passed in.
- `get_create` and `release` imply shared global summary state, so misuse across wrong compiler phases can leak or dereference stale information.
- The header exposes very little policy, so consumers must already understand when nested lowering is legal in the pass pipeline.

## Test/Build Signals
- Successful integration usually shows up indirectly: callers can enumerate nested nodes without crashes, and `lower_nested_functions` transforms those nodes correctly.
- Build failures would most likely come from mismatched declarations with `tree-nested.cc` or missing forward declarations for `cgraph_node`.
- Runtime verification should focus on iteration over nested siblings and preservation of origin links before and after unnesting.
