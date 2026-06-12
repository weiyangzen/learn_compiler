# Research: sources/coccinelle/commons/ograph_extended.mli

## Purpose
`ograph_extended.mli` defines the interface for the indexed graph abstraction where nodes may share payload values but still require unique integer-style keys. It exposes both persistent and mutable graph objects plus traversal and rendering utilities.

## Important APIs/data structures
- Module type `S` declares abstract types:
  - `key`, `edge`, `keys`, `edges`, `'node keymap`, `keyedgesmap`.
- Two class contracts:
  - `ograph_extended` returns updated objects on mutation-like operations;
  - `ograph_mutable` mutates in place.
- Traversal/rendering contracts:
  - `dfs_iter`;
  - `dfs_iter_with_path`;
  - `print_ograph_mutable_generic`;
  - specialized `print_ograph_extended` and `print_ograph_mutable`.
- Functor `Make` fixes `key` to an `int`-compatible ordered type and derives the concrete implementation.

## Control flow
- The interface documents two mutation models for the same logical graph operations: functional copy-on-update and imperative update.
- Traversal APIs are callback-driven, implying caller-provided side effects during DFS.
- Rendering APIs take output filenames and a `launch_gv` boolean, revealing an execution path that can both write files and spawn viewers.

## Dependencies
- Signature depends on OCaml `Set` and `Map` module types and on `Common.filename`.
- The generic rendering signature depends on caller-provided node-to-label/color formatting logic.

## Integration points
- Downstream analyses can instantiate the functor with domain-specific edge ordering modules while keeping a common graph API.
- The interface is designed to interoperate with the `Common` output helpers and Graphviz-based debugging flows.

## Risks
- The signature exposes low-level adjacency accessors and mutation methods but does not encode invariants such as “delete arcs before delete node,” so misuse remains possible.
- Callback-driven DFS can conceal side effects and failure propagation from the type system.
- Viewer launching in the API surface couples what could be a pure export step to environment-specific tooling.

## Test/build signals
- No tests or build instructions.
- Extensive comments in the interface capture intended use cases and invariants, which act as design-time signals for maintainers.
