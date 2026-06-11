# Research: sources/binutils-gdb/bfd/elf32-mt.c

Source group: `group-000112-287fda19b4ad`
Grouped report: `Docs/researches/groups/group-000112-287fda19b4ad_research.md`

## `sources/binutils-gdb/bfd/elf32-mt.c`

Purpose: Compact BFD ELF backend for the Morpho Technologies MT architecture. It provides relocation tables, relocation application, machine/e_flags decoding/merging, and private-flag printing.

Important symbols/configuration:
- `mt_elf_howto_table[]`: relocation descriptors for `R_MT_NONE`, `R_MT_16`, `R_MT_32`, `R_MT_32_PCREL`, `R_MT_PC16`, `R_MT_HI16`, `R_MT_LO16`.
- `mt_reloc_type_lookup` / `mt_reloc_name_lookup`: convert BFD relocation codes or names into `reloc_howto_type*`.
- `mt_info_to_howto_rela`: validates relocation type against `R_MT_max` and assigns the backend howto entry.
- `mt_elf_relocate_hi16`: MT-specific relocation helper; reads a 32-bit instruction word, adds `r_addend`, shifts right 16, and writes the high half back into the low 16 bits of the instruction.
- `mt_final_link_relocate`: default relocation path via `_bfd_final_link_relocate`.
- `mt_elf_relocate_section`: standard ELF backend relocation loop; resolves local/global symbols, skips relocatable output, dispatches `R_MT_HI16` specially, and reports linker errors via callbacks.
- `elf32_mt_machine`, `mt_elf_object_p`, `mt_elf_set_private_flags`, `mt_elf_merge_private_bfd_data`, `mt_elf_print_private_bfd_data`: manage CPU selection and private ELF flags (`EF_MT_CPU_*`).

Dependencies:
- Uses generic ELF backend services from `bfd.h`, `libbfd.h`, `elf-bfd.h`, and MT ABI constants from `elf/mt.h`.
- Relies on shared linker macros for symbol resolution and discarded-section handling.

Integration role:
- Hooks into BFD through backend macros at the end of the file and `elf32-target.h`.
- Provides the minimal MT-specific logic the generic ELF linker needs: relocation lookup/application and e_flags/CPU compatibility checks across linked objects.

Risks:
- `R_MT_HI16` handling is custom while other relocations use generic logic; any ABI nuance beyond “high 16 bits after addend” would need to be encoded here and is not.
- `HOWTO` records for some 16-bit relocations use `size = 4`, so correctness depends on BFD’s target-specific interpretation rather than intuitive byte width reading.
- Private-flag merging rejects CPU mismatches entirely; there is no compatibility lattice between `MRISC`, `MRISC2`, and `MS2`.
- `mt_elf_check_relocs` is effectively a stub; there is no target-specific first-pass relocation bookkeeping.

Study notes:
- This backend is a useful contrast with `elf32-msp430.c`: mostly generic relocation flow with one special relocation and small flag logic.
- The comment above `mt_elf_relocate_section` explicitly says it was cut-and-paste generic ELF backend structure; the real MT-specific behavior is concentrated in the relocation table, `mt_elf_relocate_hi16`, and CPU flag handling.
- `mt_elf_print_private_bfd_data` is the visible mapping from `e_flags` to human-readable CPU variants.
