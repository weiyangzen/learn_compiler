# Research: sources/binutils-gdb/gdb/python/py-progspace.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-progspace.c`
- Purpose: exposes `gdb.Progspace` objects to Python, including symbol/executable metadata, per-progspace extension lists, address lookups, and lifecycle events.
- Important symbols: `pspace_object` stores the raw `program_space*` plus Python-managed extension containers (`printers`, `frame_filters`, `frame_unwinders`, `type_printers`, `xmethods`, `missing_file_handlers`); `pspace_to_pspace_object` memoizes wrappers in a progspace registry; `PSPY_REQUIRE_VALID` guards use-after-free; observer callbacks emit executable/new/free progspace events.
- Dependencies: `program_space`, objfiles, symbol/block/SAL lookup APIs, Python event framework, observer subsystem, `gdbpy_dict_wrapper` for `__dict__`.
- Integration role: this is the anchor object for progspace-scoped Python extensions and for Python code that wants address-to-objfile/block/source resolution within a particular program space.
- Risks: wrapper validity depends on registry invalidation via `pspace_deleter`; setters only type-check `list`/`dict`, not element contents; methods such as `block_for_pc` temporarily switch current program space, so hidden global-state coupling matters.
- Study notes: `pretty_printers` here is one leg of pretty-printer lookup in `py-prettyprint.c`; `xmethods` is get-only in this file; `filename` is tolerant of invalid progspace and returns `None`, while several other getters raise on invalid objects.
