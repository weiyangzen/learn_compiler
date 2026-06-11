# Research: sources/elfutils/tests/attr-integrate-skel.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/attr-integrate-skel.c`
- Purpose: tests integrated attribute lookup on skeleton/split DWARF units.
- Important symbols: loops `dwarf_get_units`, identifies `DW_UT_skeleton`, then checks `dwarf_attr_integrate`/`dwarf_hasattr_integrate` for `DW_AT_*_base`, `low_pc`, `high_pc`, and `ranges`.
- Dependencies: `libdw` split-DWARF APIs.
- Integration role: regression coverage for “integrated” attribute resolution across skeleton and split-unit boundaries.
- Risks: prints diagnostics rather than asserting every condition; returns `-1` on missing units/debug usability.
- Study notes: the core invariant is that some attributes are absent on the split DIE itself but become visible through integration.
