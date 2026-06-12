# Research: sources/gcc/gcc/splay-tree-utils.h

## Purpose
Defines GCC’s generic splay-tree framework, including accessor adapters, rooted and rootless tree APIs, and simple node wrappers.

## Important APIs/Data Structures
- Accessor adapters: `default_splay_tree_accessors`, `default_splay_tree_accessors_with_parent`, `splay_tree_accessors_without_parent`, and `splay_tree_accessors_with_parent`.
- Core template classes: `base_splay_tree`, `rooted_splay_tree`, and `rootless_splay_tree`.
- Convenience aliases: `default_splay_tree`, `splay_tree`, and `default_rootless_splay_tree`.
- `splay_tree_node<T>` is a minimal value-holding node with `m_children[2]`.

## Control Flow
This header is primarily an interface layer plus light inline glue. `base_splay_tree` exposes structural primitives such as child insertion and printing. `rooted_splay_tree` adds mutation, lookup, splitting, and neighbor-splaying when an explicit root is known. `rootless_splay_tree` adds parent-driven operations like removing an arbitrary node, splaying an existing node to the root, ancestor searches, and node comparison. The detailed algorithm bodies are deferred to `splay-tree-utils.tcc`, which this header includes at the end.

## Dependencies
Uses `pretty_printer`, `vec<char>`, and GCC template infrastructure available from including translation units. The actual algorithm implementations are in the companion `.tcc` file, not in the listed sources.

## Integration Points
This header is meant to be reused by multiple GCC subsystems that need ordered sets with good locality and amortized logarithmic access. The accessor-based design lets clients adapt existing node layouts rather than wrapping them.

## Risks
The API is powerful but subtle: callers must maintain strict tree ordering relative to their comparator logic, and rootless operations assume valid parent links. Complexity guarantees are amortized, not worst-case balanced-tree guarantees. Because implementation details live outside the listed files, maintainers reading only this header can miss algorithmic nuances.

## Test/Build Signals
Public behavior is exercised by `splay-tree-utils.cc` selftests. This header’s compile-time signal is also significant: many methods are templates, so misuse tends to fail during instantiation rather than at runtime.
