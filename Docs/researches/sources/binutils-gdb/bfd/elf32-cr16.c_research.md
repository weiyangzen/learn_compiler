# Research: sources/binutils-gdb/bfd/elf32-cr16.c

Source group: `group-000102-7173ba152801`
Grouped report: `Docs/researches/groups/group-000102-7173ba152801_research.md`

## `sources/binutils-gdb/bfd/elf32-cr16.c`
Purpose: BFD ELF backend for CR16, covering relocation lookup/application, dynamic GOT handling, link-time relaxation, embedded reloc generation, dynamic symbol/section management, and final target registration for `elf32-cr16`.

Important symbols/configuration:
- CR16-specific linker hash extension: `struct elf32_cr16_link_hash_entry`, storing call/prologue metadata and a computed `value`.
- Reloc metadata: `cr16_reloc_map`, `cr16_elf_howto_table`, lookup helpers `elf_cr16_reloc_type_lookup`, `elf_cr16_reloc_name_lookup`, `elf_cr16_info_to_howto`.
- GOT/dynamic section setup: `_bfd_cr16_elf_create_got_section`, `_bfd_cr16_elf_create_dynamic_sections`, `_bfd_cr16_elf_adjust_dynamic_symbol`, `_bfd_cr16_elf_late_size_sections`, `_bfd_cr16_elf_finish_dynamic_symbol`, `_bfd_cr16_elf_finish_dynamic_sections`.
- Final relocation engine: `cr16_elf_final_link_relocate` plus section driver `elf32_cr16_relocate_section`.
- Relaxation machinery: `elf32_cr16_relax_section` and `elf32_cr16_relax_delete_bytes`, rewriting branch/immediate forms to smaller encodings and updating symbols/relocs.
- Alternate relocated-contents path: `elf32_cr16_get_relocated_section_contents`.
- Embedded relocs: `bfd_cr16_elf32_create_embedded_relocs`.

Dependencies/integration:
- Uses standard ELF/BFD linker plumbing similarly to the Blackfin backend: local/global symbol resolution macros, ELF dynamic-section helpers, GOT bookkeeping, and backend registration via `elf32-target.h`.
- Architecture constants come from `elf/cr16.h`; local declaration header is `elf32-cr16.h`.

Risks:
- `elf_cr16_reloc_name_lookup` has a visibly broken loop condition: `for (i = 0; ARRAY_SIZE (cr16_elf_howto_table); i++)`, which does not compare `i` against the array size and would iterate incorrectly.
- Relocation writing is highly encoding-specific, with many hand-packed bitfield transforms and ad hoc sign/range adjustments; regressions here would be hard to diagnose.
- Relaxation mutates section contents, reloc tables, and symbol tables in place; correctness depends on tightly synchronized offset updates.
- Some dynamic-link assumptions look incomplete or asymmetric compared with more mature ELF backends, especially around PLT handling and relocation tagging.

Study notes:
- The file is best read in this order: howto tables -> final relocator -> relocate_section -> relaxation -> dynamic-section hooks -> backend macros.
- `cr16_elf_final_link_relocate` is the main ISA encoding reference; each relocation case documents how CR16 instruction fields are physically packed.
- Relaxation support is a key distinguishing feature here; it is not just size accounting, it rewrites machine code and relocation types.
