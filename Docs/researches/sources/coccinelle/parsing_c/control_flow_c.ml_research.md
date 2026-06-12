# Research: sources/coccinelle/parsing_c/control_flow_c.ml
## Purpose
Defines the enriched control-flow graph representation used by Coccinelle, preserving enough AST and token identity to support CTL matching, flow-to-AST reconstruction, and transformation-aware control reasoning.

## Important APIs/data structures
- `node2` is the central CFG node algebra, covering statement headers, braces, control delimiters, return/break/goto nodes, CPP/define/include nodes, and CTL-only marker nodes such as `TrueNode`, `AfterNode`, and `FallThroughNode`.
- `nodeinfo` carries statement labels, break/continue parent labels, loop marking, and fake-node status.
- Graph infrastructure comes from `Ograph_extended` via `Key`, `KeySet`, `KeyMap`, `Edge`, `KeyEdgeSet`, `G`, and `type cflow`.

## Control flow
- The file itself does not build CFGs; it provides constructors and extractors used by the builder.
- Helper flow is centered on node wrapping/unwrapping, key lookup (`first_node`, `find_node`), node removal with edge rewiring (`remove_one_node`), and statement recovery (`extract_fullstatement`).
- Label display can be injected into node debug strings based on `Flag_parsing_c.show_flow_labels`.

## Dependencies
- Uses `Common`, `Ast_c`, `Flag_parsing_c`, and `Ograph_extended`.
- Assumes the AST’s fake-token and statement-wrapping conventions.

## Integration points
- `control_flow_c_build` is the primary producer of `cflow` graphs.
- CTL and transformation layers consume node labels, branch markers, and statement extraction to align CFG and AST views.

## Risks
- The node algebra is intentionally larger than a normal compiler CFG, so downstream exhaustive matches are fragile to representation changes.
- `remove_one_node` assumes predecessor existence and rewires edges mechanically; misuse can damage graph invariants.
- Debug strings carry semantic cues for diagnostics but are not a stable machine API.

## Test/build signals
- Strong interface coupling with `control_flow_c_build.mli`; representation drift breaks compilation broadly.
- Correctness is usually validated indirectly via CFG-based matching, dead-code checks, and AST reconstruction rather than isolated unit tests.
