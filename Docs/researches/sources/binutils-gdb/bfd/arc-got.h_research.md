# Research: sources/binutils-gdb/bfd/arc-got.h

Source group: `group-000085-d45fae017cb6`
Grouped report: `Docs/researches/groups/group-000085-d45fae017cb6_research.md`

## `sources/binutils-gdb/bfd/arc-got.h`
- Purpose: ARC ELF linker-side GOT/TLS bookkeeping helper header. It tracks per-symbol GOT entries, reserves GOT and relocation space, patches final GOT contents for static/local cases, and emits dynamic relocations for GOT/TLS entries.
- Important symbols/configuration:
  - TLS/GOT enums: `tls_type_e` (`GOT_NORMAL`, `GOT_TLS_GD`, `GOT_TLS_IE`, `GOT_TLS_LE`) and `tls_got_entries`.
  - Per-entry state: `struct got_entry` with `offset`, `processed`, `created_dyn_relocation`, and `existing_entries`.
  - Local GOT storage: `arc_get_local_got_ents()` allocates `elf_local_got_ents(abfd)` sized by `elf_symtab_hdr(abfd).sh_info`.
  - Reloc classification: `tls_type_for_reloc`, `arc_got_entry_type_for_reloc`.
  - Reservation/update path: `arc_fill_got_info_for_reloc`, `relocate_fix_got_relocs_for_got_info`, `create_got_dynrelocs_for_{single_entry,got_info}`.
  - `ADD_SYMBOL_REF_SEC_AND_RELOC` is a side-effect macro that both captures current section size as the future GOT offset and increments `.got`/`.rel.got` sizes plus optional dynsym registration.
- Dependencies: ELF/BFD linker internals such as `elf_hash_table`, `elf_local_got_ents`, `elf_arc_link_hash_entry`, `bfd_elf_link_record_dynamic_symbol`, `ADD_RELA`, `ARC_DEBUG`, `is_reloc_for_GOT`, `is_reloc_for_TLS`, and `arc_relocation_data`.
- Integration role: this is not a standalone module; it is meant to be included by ARC ELF backend code that already owns GOT sections, relocation emission, and ARC-specific hash entries. It centralizes GOT entry lifetime and TLS model policy.
- Risks:
  - Ownership is manual: `new_got_entry_to_list` uses `xmalloc`, so cleanup must happen elsewhere.
  - Logic is duplicated between `tls_type_for_reloc` and `arc_got_entry_type_for_reloc`; divergence risk is high.
  - The macro-based size reservation is non-obvious and relies on statement ordering.
  - The visible snippet has suspicious debug references (`sym_value`, `symbol_name`) that are not clearly defined in scope, so this area deserves a compile-level sanity check.
  - TLS behavior is partly incomplete by comment: local-symbol TLS dynamic-reloc handling is noted as TODO.
- Study notes: trace one relocation through `arc_got_entry_type_for_reloc` -> `arc_fill_got_info_for_reloc` -> `relocate_fix_got_relocs_for_got_info` -> `create_got_dynrelocs_for_got_info`. That sequence explains most GOT/TLS state transitions.
