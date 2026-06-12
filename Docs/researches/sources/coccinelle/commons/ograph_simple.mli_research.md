# Research: sources/coccinelle/commons/ograph_simple.mli

## Purpose
`ograph_simple.mli` defines the public interface for the caller-keyed mutable graph abstraction. It exposes the storage/query methods needed for graph manipulation and a generic Graphviz printer.

## Important APIs/data structures
- Module type `S` abstracts:
  - `key`, `node`, `edge`, `keys`, `edges`, `keynodemap`, `keyedgesmap`.
- Public class `ograph_mutable` offers:
  - node lifecycle operations;
  - arc lifecycle operations;
  - adjacency accessors;
  - derived queries `ancestors` and `leaf_nodes`;
  - `del_leaf_node_and_its_edges`.
- Functor `Make` instantiates the interface from ordered/set/map modules.

## Control flow
- The interface exposes imperative graph mutation only; unlike `ograph_extended`, there is no persistent object variant.
- The presence of `ancestors` and leaf-deletion APIs indicates intended workflows around pruning DAG-like structures and querying reverse reachability.
- `print_ograph_generic` is callback-based, so rendering control is delegated to caller formatting functions while file emission remains inside the module.

## Dependencies
- Depends on functor inputs from `Set` and `Map`.
- References `Common.filename` in the printer signature.

## Integration points
- Intended for modules that already have meaningful node keys and do not need auto-generated integer identifiers.
- Works alongside other `commons` infrastructure via `Common` path/output helpers.

## Risks
- The interface does not encode graph invariants or acyclicity, even though some operations such as ancestor closure and leaf pruning are easiest to reason about on DAGs.
- Since internal maps are exposed through accessor methods, external code can build assumptions around exact storage semantics.

## Test/build signals
- No embedded tests.
- The concise interface plus explanatory comment positions this module as a specialized but reusable infrastructure component within the `commons` library.
