# Research: sources/elfutils/libdwfl/relocate.c

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl/relocate.c`
Implements libdwfl’s ET_REL debug-section relocation path: `__libdwfl_reset_sh_addr` clears cached `sh_addr` on relocatable inputs, `__libdwfl_relocate_value` resolves section load addresses via `callbacks->section_address`, `relocate_getsym`/`resolve_symbol` turn relocation symbols into absolute values, and `relocate_section`/`__libdwfl_relocate*` apply `SHT_REL`/`SHT_RELA` entries in place. Key dependencies are libelf `gelf_*`, libdwfl internals, and libebl `ebl_reloc_simple_type`/`ebl_debugscn_p`; notable safeguards are decompression before access and refusing relocations whose raw section buffers overlap mmapped ELF headers, while major limits/risks are that only “simple” relocation encodings are handled, partial mode mutates relocation sections by zeroing/compacting handled entries, and unresolved/common symbols fall back to a best-effort modulelist search.
