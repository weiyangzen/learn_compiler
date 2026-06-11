# Research: sources/binutils-gdb/gdbsupport/gdb_splay_tree.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_splay_tree.h`
Tiny RAII wrapper exposing `gdb_splay_tree_up` with a deleter calling `splay_tree_delete`. No logic of its own; it just aligns C splay-tree lifetime with C++ ownership.
