# Research: sources/binutils-gdb/bfd/elf-vxworks.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-vxworks.c`
- Purpose: shared ELF support for VxWorks targets, mainly around magic GOT symbols, special dynamic sections/tags, and relocation rewriting for loader expectations.
- Important symbols/config: `elf_vxworks_gott_symbol_p` recognizes `__GOTT_BASE__` and `__GOTT_INDEX__`; `elf_vxworks_add_symbol_hook` temporarily weakens those symbols for PIC/shared cases; `elf_vxworks_create_dynamic_sections` may create `.rel[a].plt.unloaded`; `elf_vxworks_emit_relocs` rewrites some relocs against generated PLT-like definitions to section-relative form; TLS-specific dynamic tags are added/finalized by `elf_vxworks_add_dynamic_entries` and `elf_vxworks_finish_dynamic_entry`.
- Dependencies/integration: hooks into generic ELF dynamic-tag creation, output-symbol emission, final write processing, and relocation emission; depends on backend `default_use_rela_p`, `log_file_align`, and generic ELF hash-table symbols like `hgot`/`hplt`.
- Risks: magic-symbol handling is ABI-specific and string-based; the weak/global binding round-trip relies on both input and output hooks firing; relocation rewriting is subtle because it rewrites symbol relocs into section relocs for the VxWorks loader; the code visibly uses `ELF32_R_INFO/TYPE` in common helpers, so class assumptions merit checking in concrete target backends.
- Study notes: VxWorks adds nonstandard dynamic tags for `.tls_data` and `.tls_vars`; `_bfd_elf_maybe_vxworks_add_dynamic_tags` is the wrapper that preserves generic behavior outside VxWorks mode.
