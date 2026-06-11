## `sources/binutils-gdb/bfd/elf32-ppc.c` (partial chunk 1/2)

**Purpose**  
This file is the 32-bit PowerPC ELF backend for BFD/binutils. In this chunk it defines the target’s relocation metadata and much of the linker-side policy for PPC32 ELF: GOT/PLT/glink creation, TLS handling and optimization, VLE relocation support, APUinfo aggregation, ABI/object-attribute merging, dynamic relocation sizing, relaxation/trampoline generation, and the early half of relocation application.

**Important symbols and configuration**
- `TARGET_KEEP_UNUSED_SECTION_SYMBOLS` keeps section symbols even if apparently unused; comment says Linux `recordmcount` depends on them.
- Relocation table setup:
  - `ppc_elf_howto_raw[]`, `ppc_elf_howto_table[]`, `HOW(...)`
  - lookup/init helpers: `ppc_elf_howto_init`, `ppc_elf_reloc_type_lookup`, `ppc_elf_reloc_name_lookup`, `ppc_elf_info_to_howto`
  - special handlers: `ppc_elf_addr16_ha_reloc`, `ppc_elf_unhandled_reloc`
- PLT/GOT/glink constants and encodings:
  - `ELF_DYNAMIC_INTERPRETER`
  - old/new PLT constants: `PLT_NUM_SINGLE_ENTRIES`, `GLINK_PLTRESOLVE`, `GLINK_ENTRY_SIZE(...)`
  - VxWorks PLT templates: `ppc_elf_vxworks_plt_entry`, `ppc_elf_vxworks_plt0_entry`, PIC variants
  - many instruction constants (`LIS_11`, `LWZ_11_11`, `BCTR`, etc.) used to synthesize stubs and patch code
- TLS constants and flags:
  - `TP_OFFSET`, `DTP_OFFSET`
  - TLS usage bits in `ppc_elf_link_hash_entry::tls_mask`: `TLS_GD`, `TLS_LD`, `TLS_TPREL`, `TLS_DTPREL`, `TLS_MARK`, `TLS_GDIE`
- PPC-specific per-object / per-link state:
  - `struct ppc_elf_obj_tdata`
  - `struct plt_entry`
  - `struct ppc_dyn_relocs`
  - `struct ppc_elf_link_hash_entry`
  - `struct ppc_elf_link_hash_table`
  - `struct ppc_elf_relax_info`
- Section/config helpers:
  - `ppc_elf_special_sections[]`, `ppc_alt_plt`
  - section flags aliases on `asection`: `has_tls_reloc`, `nomark_tls_get_addr`, `has_pltcall`

**Dependencies visible in this chunk**
- Core BFD/ELF infrastructure: `bfd.h`, `bfdlink.h`, `libbfd.h`, `elf-bfd.h`
- PPC ELF ABI definitions: `elf/ppc.h`, `elf32-ppc.h`
- VxWorks integration: `elf-vxworks.h`
- opcode definitions: `opcode/ppc.h`
- Uses many generic backend hooks/helpers such as `_bfd_elf_*`, `bfd_elf_generic_reloc`, `bfd_elf_tls_setup`, `_bfd_elf_create_dynamic_sections`, `_bfd_elf_adjust_dynamic_copy`, `_bfd_elf_get_synthetic_symtab`, etc.

**Integration role**
- Object-file recognition/setup:
  - `ppc_elf_mkobject`, `ppc_elf_object_p`, `_bfd_elf_ppc_set_arch`, `ppc_elf_set_private_flags`
- Core-note and section decoding hooks:
  - `ppc_elf_grok_prstatus`, `ppc_elf_grok_psinfo`, `ppc_elf_write_core_note`
  - `ppc_elf_section_from_shdr`, `ppc_elf_fake_sections`, `ppc_elf_get_sec_type_attr`
- Linker section/dynamic section creation:
  - `ppc_elf_create_got`, `ppc_elf_create_glink`, `ppc_elf_create_dynamic_sections`, `ppc_elf_create_linker_section`
- First-pass relocation analysis:
  - `ppc_elf_check_relocs` is the main accounting pass; it detects GOT/PLT/TLS/SDA needs, dynamic reloc needs, old-vs-new PLT forcing, IFUNC handling, and GC-related vtable relocs.
- Optimization/layout passes:
  - `ppc_elf_select_plt_layout`
  - `ppc_elf_inline_plt`
  - `ppc_elf_tls_setup`, `ppc_elf_tls_optimize`
  - `ppc_elf_late_size_sections`
  - `ppc_elf_relax_section`
- Relocation execution:
  - `ppc_elf_relocate_section` begins here and already shows TLS rewrite logic, GOT/PLT materialization, SDA/VLE handling, dynamic reloc emission, and relaxation-reloc consumption.

**Risks / tricky behavior**
- This backend is stateful and cross-pass heavy: `check_relocs`, TLS optimization, dynreloc allocation, late sizing, relaxation, and final relocation all depend on flags cached earlier.
- PLT selection is heuristic and can be forced back to old bss-plt by specific inputs (`_mcount`, old PIC patterns, `REL16` presence/absence, `_GLOBAL_OFFSET_TABLE_` usage).
- TLS optimization is fragile by design; missing marker relocs or unexpected instruction shapes disable optimization or fall back conservatively.
- IFUNC handling is deeply intertwined with PLT/GOT/dynamic reloc generation and differs for local/global and PIC/non-PIC cases.
- VLE relocation fixups may silently coerce relocation format when `vle_reloc_fixup` is enabled; otherwise they report opcode/reloc mismatches.
- Protected-variable copy-reloc avoidance uses PPC-specific PIC fixup rewriting and section tail patch space; this is subtle and easy to regress.
- Relaxation/trampoline logic mutates relocation streams in place (`R_PPC_RELAX*`) and extends section size with synthetic code/NOP relocs.
- APUinfo handling uses file-global linked-list state (`head`, `apuinfo_set`), so sequencing matters.

**Study notes**
- Read this chunk in pass order, not source order: `ppc_elf_check_relocs` -> `ppc_elf_tls_optimize` -> `allocate_dynrelocs`/`ppc_elf_late_size_sections` -> `ppc_elf_relax_section` -> `ppc_elf_relocate_section`.
- Track three parallel mechanisms separately:
  - address relocations (`ADDR*`, `REL*`, `SECTOFF*`)
  - indirection machinery (GOT/PLT/glink, IFUNC, dynamic relocs)
  - ABI extensions (TLS, SDA/EABI, VLE, VxWorks)
- The linker hash extensions (`tls_mask`, `has_sda_refs`, `has_addr16_ha/lo`) are key because later passes consume them as decisions, not just counters.
- The chunk ends mid-handler for 16-bit-style relocations, so the relocation-application logic is incomplete in this view.
