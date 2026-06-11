# Research: sources/binutils-gdb/gdb/addrmap.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/addrmap.c`
Purpose: implementation of a transition-based address map used to associate address ranges with GDB objects efficiently.

Important symbols/configuration:
- Two representations:
  - `addrmap_fixed`: sorted transition array, fast lookup/compact storage.
  - `addrmap_mutable`: splay-tree-backed editable map.
- `set_empty` is the key mutation primitive: it only fills previously unmapped (`NULL`) regions.
- `addrmap_dump` prints transition boundaries, with optional filtering and annotation.

Dependencies/integration:
- Uses `splay-tree.h`, `gdb_obstack`, `function_view`, selftest infrastructure.
- `addrmap_fixed` is constructed from a mutable map and stored on an obstack.

Risks:
- Mutable keys are heap-allocated `CORE_ADDR*` wrappers because `splay_tree_key` may not match address size; this is easy to overlook.
- `set_empty` uses inclusive end addresses and has explicit `CORE_ADDR_MAX` handling, which is unusual but deliberate.
- Comments in `addrmap.h` mention leaking deleted node keys until container teardown; here `splay_tree_delete` frees surviving keys via `xfree_wrapper`, but deletion behavior depends on splay-tree library semantics.

Study notes:
- The data model is “transition points”, not explicit intervals.
- Binary search in `addrmap_fixed::do_find` is written carefully to keep the midpoint rounded upward so two-element ranges converge correctly.
