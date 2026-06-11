# Research: sources/binutils-gdb/bfd/elf-s390-common.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-s390-common.c`
- Purpose: shared S/390 backend helpers used by both 32-bit and 64-bit ELF implementations, focused on IFUNC support, GOT/PLT geometry, reloc sorting policy, local per-symbol tables, and object attribute merging.
- Important symbols/config: `s390_is_ifunc_symbol_p` treats symbols as IFUNC either by `STT_GNU_IFUNC` or saved resolver address; GOT helpers (`s390_got_pointer`, `s390_got_offset`, `s390_gotplt_offset`) encode ABI assumptions; `s390_elf_create_ifunc_sections` and `s390_elf_allocate_ifunc_dyn_relocs` create/size `.iplt`, `.igot.plt`, `.rela.iplt`, and optional `.rela.ifunc`.
- Dependencies/integration: assumes surrounding S/390 backend types like `elf_s390_link_hash_table` and `elf_s390_link_hash_entry`; works with generic ELF hash tables, dynamic reloc lists, and object attribute APIs.
- Risks: IFUNC allocation mutates symbol identity and value for pointer-equality reasons, which is correct but subtle; GOT ordering helpers assert layout assumptions instead of tolerating unusual linker scripts; `s390_elf_allocate_ifunc_dyn_relocs` has many control-flow cases for PIE/PDE/shared/local handling and can silently discard precomputed dynamic reloc structures.
- Study notes: `elf_s390_elf_sort_relocs_p` intentionally avoids sorting code-section relocs to preserve TLS optimization patterns; `elf_s390_merge_obj_attributes` only visibly handles `Tag_GNU_S390_ABI_Vector` directly, then defers common GNU attribute merging to generic code.
