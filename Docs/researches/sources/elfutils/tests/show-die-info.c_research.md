# Research: sources/elfutils/tests/show-die-info.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/show-die-info.c`
Purpose: recursive DWARF DIE inspector that cross-checks many convenience APIs against raw attribute access. Important symbols are `dwarf_tag_string`, `dwarf_attr_string`, and `handle`, which prints DIE metadata and verifies `dwarf_lowpc`, `dwarf_highpc`, `dwarf_bytesize`, `dwarf_bitsize`, `dwarf_bitoffset`, `dwarf_srclang`, `dwarf_arrayorder`, `dwarf_formstring`, `dwarf_whatform`, and `dwarf_whatattr`. Integration role is broad libdw API self-consistency coverage; risks are verbosity, recursive traversal without cycle concerns only because DWARF DIE trees are acyclic, and coupling to internal `known-dwarf.h`.
