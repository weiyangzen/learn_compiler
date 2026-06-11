# Research: sources/bpf-next/drivers/gpu/drm/radeon/atom-names.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atom-names.h`
- Debug-only name tables for ATOM opcodes, table IDs, and IO spaces.
- Important symbols: `atom_op_names`, `atom_table_names`, `atom_io_names`, with corresponding `*_CNT` constants enabled only under `ATOM_DEBUG`.
- Dependencies: `atom.h` and compile-time `ATOM_DEBUG`.
- Integration role: improves tracing/log readability during AtomBIOS interpreter debugging without affecting release builds.
- Study note: counts are fixed constants; if opcode/table enums drift, these arrays can silently become incomplete or mismatched.
