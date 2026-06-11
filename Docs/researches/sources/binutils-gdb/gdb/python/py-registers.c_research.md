# Research: sources/binutils-gdb/gdb/python/py-registers.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-registers.c`
- Purpose: exposes register descriptors and register groups to Python, including cached descriptors, iterators, and register-id parsing.
- Important symbols: `register_descriptor_object` (`regnum`, `gdbarch*`), `reggroup_object`, iterator types for groups and descriptors, per-arch cache `gdbpy_register_object_data`, global reggroup cache `gdbpy_reggroup_object_map`, `gdbpy_parse_register_id`.
- Dependencies: architecture/reggroup APIs, user register mapping, per-arch registries, Python C API.
- Integration role: lets Python enumerate architecture registers, resolve group membership, and accept flexible register identifiers in higher-level APIs.
- Risks: cached wrappers embed raw `gdbarch*`; global reggroup cache is manually cleared only in finalizer; `gdbpy_parse_register_id` accepts names, ints, or descriptor objects, so error cases depend on current architecture and mapping tables.
- Study notes: descriptor iteration filters out unnamed registers and group-incompatible registers; descriptor lookup by name uses `user_reg_map_name_to_regnum`, not direct raw register naming only.
