# Research: sources/binutils-gdb/bfd/elfxx-sparc.h

Source group: `group-000136-5b75a6b6d2c5`
Grouped report: `Docs/researches/groups/group-000136-5b75a6b6d2c5_research.md`

## `sources/binutils-gdb/bfd/elfxx-sparc.h`
Purpose: SPARC ELF backend private header shared by SPARC ELF implementation units. It defines SPARC-specific section/link-hash extensions and declares the backend hook surface used by the generic ELF target machinery.

Important symbols and configuration:
- `struct _bfd_sparc_elf_section_data`: extends per-section ELF data with `do_relax` and `reloc_count`.
- Macros `sec_do_relax(sec)` and `canon_reloc_count(sec)`: typed accessors into `used_by_bfd` section-private state.
- `struct _bfd_sparc_elf_app_reg`: metadata for SPARC application register symbols (`bind`, `shndx`, source `abfd`, optional `name`).
- `struct _bfd_sparc_elf_link_hash_table`: SPARC-specific linker hash table extension.
  - Holds `tls_ldm_got` as either refcount or assigned GOT offset.
  - Stores local IFUNC support structures: `loc_hash_table`, `loc_hash_memory`.
  - Stores VxWorks-only `.rela.plt.unloaded` section pointer `srelplt2`.
  - Encapsulates ABI-specific function pointers and constants: word writer, `r_info` builder, symbol-index extractor, PLT builder, interpreter path, alignment, word/RELA sizes, TLS relocation numbers.
  - `app_regs[4]` supports 64-bit `STT_REGISTER` dynamic symbol emission.
- `_bfd_sparc_elf_hash_table(p)`: checked cast from generic `link_info->hash` to SPARC backend hash table based on `SPARC_ELF_DATA`.

Dependencies:
- `elf/common.h` and `elf/internal.h` for ELF core types and backend-private structures.
- Coupled directly to generic BFD/ELF internals: `struct elf_link_hash_table`, `Elf_Internal_Rela`, `Elf_Internal_Sym`, `asection`, `bfd_link_info`.

Integration role:
- Serves as the contract between `elfxx-sparc.c` and any SPARC ELF target wrappers. The generic ELF target template can call the declared hook functions, while SPARC source files share exact layouts for section-private and link-private data.
- Encodes the backend’s ABI split strategy: callers do not hardcode 32/64-bit details; they use function pointers and constants stored in the SPARC hash table.

Risks and study notes:
- The header exposes backend-private structure layout, so field ordering/name changes are ABI-sensitive within BFD internals.
- `tls_ldm_got` being a union means callers must know whether they are in counting or placement phase.
- Good entry points for understanding the backend interface are the prototypes grouped here: they map almost one-for-one to generic ELF backend hook slots.
