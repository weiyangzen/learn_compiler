# Research: sources/binutils-gdb/bfd/coff-mcore.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-mcore.c`
- Purpose: PE-only MCore COFF backend with architecture-specific relocation table and custom relocation/link logic.
- Important symbols/configuration: `mcore_coff_howto_table[]` defines MCore relocations including unsupported PC-relative immediates, `ADDR32`, `PCREL_32`, `JSR_IMM11BY2`, and `RVA`; `mcore_hash_table` extends linker-global COFF state; `coff_mcore_relocate_section()` is the custom final-link relocation driver.
- Dependencies: relies on `coff/mcore.h`, `coff/pe.h`, `libcoff.h`, and `coffcode.h`; PE image-base handling is built into `coff_mcore_rtype_to_howto()` and `mcore_emit_base_file_entry()`.
- Integration role: supplies MCore relocation/name lookup hooks, relocation execution, `.reloc` emission policy, and final target vectors through `coffcode.h`.
- Behavior details: unsupported relocations call `mcore_coff_unsupported_reloc()` and return `bfd_reloc_notsupported`; `coff_mcore_rtype_to_howto()` contains special addend handling for `RVA` and PC-relative relocs; `coff_mcore_relocate_section()` refuses endian-mismatched links, resolves symbols/sections manually, then uses `_bfd_relocate_contents` or `_bfd_final_link_relocate` depending on reloc type.
- Risks: several comments mark logic as guesses or incomplete (`sec->vma - 2` for PC-relative addend, “XXX fixme” around non-RVA relocation style); some howtos are intentionally unsupported; the file references TOC/import/thunk fields in its hash table but the visible excerpt does not use them.
- Study notes: this backend is more hand-written than the skeletal PE backends but still has obvious unfinished areas. Track `mcore_coff_reloc_type_lookup` -> `coff_mcore_rtype_to_howto` -> `coff_mcore_relocate_section`.
