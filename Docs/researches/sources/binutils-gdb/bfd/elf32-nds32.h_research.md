# Research: sources/binutils-gdb/bfd/elf32-nds32.h

Source group: `group-000113-a6a0d9d8f840`
Grouped report: `Docs/researches/groups/group-000113-a6a0d9d8f840_research.md`

## `sources/binutils-gdb/bfd/elf32-nds32.h`
Purpose: NDS32 ELF32 backend support header for BFD. It mainly defines relocation flag encodings, helper macros, target-private data structures, and externs that the `.c` backend uses for relaxation, TLS handling, and link-time target options.

Important symbols/configuration:
- `R_NDS32_RELAX_ENTRY_*`, `R_NDS32_INSN16_*`, and `R_NDS32_RELAX_REGION_*` define bitfields stored in relocation addends for linker relaxation decisions.
- `enum { NDS32_LOADSTORE_* }` tags load/store relocation classes.
- `struct section_id_list_t` is a simple linked list for section IDs.
- `struct elf_nds32_link_hash_table` extends `elf_link_hash_table` with NDS32-specific linker options and state:
  - relaxation toggles like `relax_fp_as_gp`, `hyper_relax`, `load_store_relax`
  - TLS-desc bookkeeping: `tls_trampoline`, `next_tls_desc_index`, `num_tls_desc`
  - GOT/PLT sizing state: `sgotplt_jump_table_size`
  - `use_rel` chooses REL vs RELA behavior.
- Macros `nds32_elf_hash_table`, `elf32_nds32_compute_jump_table_size`, and `elf32_nds32_local_tlsdesc_gotent` are backend accessors.

Dependencies/integration role:
- Depends on core BFD/ELF types such as `bfd`, `asection`, `bfd_vma`, `bfd_link_info`, and target-private `elf_nds32_tdata`.
- Declares backend helpers like `elf32_nds32_check_relax_group`, `nds32_elf_unify_tls_model`, and 16/32-bit instruction conversion routines. This header is the ABI contract between NDS32 backend implementation files and generic ELF/BFD machinery.

Risks:
- Many semantics are encoded as magic bits inside `r_addend`; misuse or version drift can silently break relaxation/TLS processing.
- Comments note some values are “used by linker internally only,” so external consumers should not rely on stable numeric meaning.
- `FILE *sym_ld_script` in the hash table implies side-effectful output generation during linking.

Study notes:
- Read this as target metadata, not algorithmic logic.
- Focus first on the `elf_nds32_link_hash_table` fields, then map each relocation flag group to the specific relocation kinds named in comments.
