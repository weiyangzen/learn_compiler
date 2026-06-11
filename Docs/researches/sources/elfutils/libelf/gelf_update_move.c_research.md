# Research: sources/elfutils/libelf/gelf_update_move.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_move.c`
Writes one `GElf_Move` record back into section data. For 32-bit objects it checks that `m_poffset` and packed `m_info` components fit the narrower format, rebuilds `ELF32_M_INFO`, and stores the rest; 64-bit objects are written directly. This is the clearest example of GElf-to-class narrowing with bitfield repacking plus section dirty tracking.
