# Research: sources/bison/src/relation.h

Purpose
- Defines the compact relation representation and declares the graph utility entry points used by other Bison analyses.

Important APIs/Data Structures
- Defines `relation_node`, `relation_nodes`, `relation`, and the sentinel `END_NODE`.
- Declares `relation_node_print` for caller-controlled node formatting.
- Declares `relation_print`, `relation_digraph`, and `relation_transpose`.

Control Flow
- The header encodes a simple lifecycle: callers allocate adjacency lists, optionally print or close over them, and may destructively transpose them.
- `relation_digraph` documents the in-place extension contract for `bitsetv function`.

Dependencies
- Requires `size_t`, `FILE`, and `bitsetv` visibility from the including unit.
- Encodes adjacency lists as null-free arrays ending with `END_NODE`, so callers must follow that memory convention.

Integration Points
- Shared by modules that model grammar or precedence relations as sparse graphs without introducing custom containers per pass.
- The type aliases make it easy to interoperate with generic allocation and bitset utilities.

Risks
- The API is intentionally low level; malformed adjacency arrays or missing `END_NODE` terminators will corrupt traversal.
- `relation_transpose` being destructive is easy to misuse if the caller expects persistence.

Test/Build Signals
- Build failures would mostly come from missing `bitsetv` includes or incompatible type declarations.
- Good unit coverage would check sentinel handling, printed formatting, and preservation of node counts through transpose.
