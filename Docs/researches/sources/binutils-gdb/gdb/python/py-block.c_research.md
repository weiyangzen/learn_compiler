# Research: sources/binutils-gdb/gdb/python/py-block.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-block.c`
- Implements `gdb.Block` and `gdb.BlockIterator`, wrapping symbol blocks plus iteration over contained symbols.
- Important mechanics: `block_to_block_object` caches one Python object per `(objfile, block)` in an `htab`; invalidation occurs via `block_object_del` when the objfile registry is cleared. Access is guarded by `BLPY_REQUIRE_VALID`.
- Exposed API includes attributes like `start`, `end`, `ranges`, `function`, `superblock`, `global_block`, `static_block`, `subblocks`, `is_static`, `is_global`; mapping lookup `block["name"]`; iterator protocol over symbols.
- Dependencies: `block`, `symtab`, `dictionary`, objfile registry, symbol conversion helpers, Python type machinery.
- Integration role: lets Python introspect lexical scopes and symbols while preserving object identity across repeated lookups.
- Risks/study notes: equality/hash are by Python object identity, not structural block identity. `subblocks` scans the whole blockvector of the CU, so repeated use may be relatively expensive.
