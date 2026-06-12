# Research: sources/coccinelle/parsing_c/control_flow_c.mli
## Purpose
Publishes the enriched CFG data model and graph utility API used across Coccinelle’s control-flow analyses.

## Important APIs/data structures
- Exposes `node`, `node2`, `nodeinfo`, `after_type`, `edge`, graph modules, and `type cflow`.
- Exposes constructors/extractors such as `unwrap`, `rewrap`, `extract_labels`, `extract_fullstatement`, `mk_node`, `mk_fake_node`, `first_node`, `find_node`, and `remove_one_node`.

## Control flow
- Interface only; it specifies a mutable graph API layered over ordered key/edge sets and maps.
- The presence of statement-recovery and fake-node helpers signals that callers are expected to move between CFG and AST representations.

## Dependencies
- Depends on `Ast_c` and `Ograph_extended` types.
- Public graph module aliases expose underlying set/map signatures to consumers.

## Integration points
- Builder, analysis, and transformation code all share this contract.
- The exported graph modules make external traversal/manipulation possible without rewrapping the graph representation.

## Risks
- Public exposure of the detailed node algebra makes internal representation changes expensive.
- Mutable graph operations plus exposed node constructors enable callers to create inconsistent graphs if they bypass builder conventions.

## Test/build signals
- Compile-time exhaustiveness and signature matching are the primary immediate checks.
- Behavioral validation depends on CFG-building tests and CTL/matching workloads that exercise the exported node space.
