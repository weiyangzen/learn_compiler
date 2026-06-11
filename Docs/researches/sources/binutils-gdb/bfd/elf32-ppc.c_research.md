# Research: sources/binutils-gdb/bfd/elf32-ppc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf32-ppc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-ppc.c/chunk-9b00c4ffc370-00001-of-00002_research.md` |
| 2 | 262144-310104 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-ppc.c/chunk-9b00c4ffc370-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9b00c4ffc370-00001-of-00002`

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

### Chunk 2: `chunk-9b00c4ffc370-00002-of-00002`

## `sources/binutils-gdb/bfd/elf32-ppc.c`

Partial view covers late-stage 32-bit PowerPC ELF relocation/link finishing logic: final relocation application and error handling, PLT/GOT/glink emission, dynamic symbol finalization, `.dynamic` section fixups, and backend registration for generic ELF, FreeBSD, and VxWorks targets.

Purpose:
- Completes relocations after section layout is known, including PowerPC-specific instruction-field quirks.
- Materializes PLT entries, glink stubs, GOT contents, dynamic relocations, and `.eh_frame` data for linker-synthesized code.
- Selects backend behavior via macro wiring for multiple OS/ABI variants.

Important symbols and configuration:
- Relocation/application path:
  - Special masking for DS/DQ-form instructions preserves opcode bits when handling certain relocations.
  - `R_PPC_REL16DX_HA` is handled manually instead of `_bfd_final_link_relocate`.
  - Overflow policy is adjusted dynamically for some 16-bit instruction immediates (`cmpli`, `andi`, `ori`, `xori`) by cloning `howto` into `alt_howto`.
  - Reloc failures route through `report_reloc`; deleted relocs shrink section headers and `reloc_count`.
- PPC476 workaround:
  - Enabled by `htab->params->ppc476_workaround`.
  - Rewrites page-end instructions into patch areas, adjusts static and dynamic relocs, and handles conditional branch rewriting carefully.
  - Avoids touching words that look like data-in-text based on reloc type checks.
- PLT/glink:
  - `write_global_sym_plt` writes global-symbol PLT entries and corresponding `.rela.plt`/auxiliary reloc data.
  - `ppc_finish_symbols` does the same for local symbols and IFUNC locals.
  - `write_glink_stub` is the visible integration point for per-entry resolver stubs.
  - PLT behavior is keyed by `htab->plt_type` (`PLT_NEW`, `PLT_OLD`, `PLT_VXWORKS`) and PIC/non-PIC state.
- Dynamic symbol/dynamic section finishing:
  - `ppc_elf_finish_dynamic_symbol` handles undefined function symbols with PLT entries, IFUNC-in-executable glink redirection, and `R_PPC_COPY`.
  - `ppc_elf_reloc_type_class` classifies relocations for generic ELF logic (`relative`, `plt`, `copy`, `ifunc`).
  - `ppc_elf_finish_dynamic_sections` fills `DT_PLTGOT`, `DT_PLTRELSZ`, `DT_JMPREL`, `DT_PPC_GOT`, GOT bootstrap words, VxWorks PLT0, glink branch table, resolver stub, and glink `.eh_frame`.
- Backend registration:
  - Macro block maps BFD/ELF hooks such as `elf_backend_relocate_section`, `elf_backend_finish_dynamic_sections`, `bfd_elf32_bfd_relax_section`, etc.
  - Re-includes `elf32-target.h` three times to instantiate generic PPC ELF, FreeBSD, and optionally VxWorks backends.
  - VxWorks overrides include `ppc_elf_vxworks_get_sec_type_attr`, `ppc_elf_vxworks_link_hash_table_create`, `ppc_elf_vxworks_add_symbol_hook`, and backend flags for PLT/GOT semantics.

Dependencies visible in this chunk:
- BFD/ELF core helpers: `bfd_get_32`, `bfd_put_32`, `_bfd_final_link_relocate`, `_bfd_elf_section_offset`, `_bfd_elf_write_linker_section_eh_frame`, `bfd_elf32_swap_*`, `swap_reloc_out`, `count_and_swap_reloc_out`.
- ELF/BFD data structures: `bfd_link_info`, `ppc_elf_link_hash_table`, `elf_link_hash_entry`, `Elf_Internal_Rela`, `Elf_Internal_Sym`, `Elf_Internal_Dyn`, `asection`.
- PowerPC-specific constants/macros: `R_PPC_*`, `PPC_HA`, `PPC_LO`, `B`, `BA`, `BCTR`, `NOP`, branch-predict bit handling, opcode tests on raw instruction words.
- Optional OS support: `elf_vxworks_*` helpers under `OBJ_MAYBE_ELF_VXWORKS`.

Integration role:
- This code is on the linker backend’s critical path after symbol resolution and section placement.
- It bridges generic ELF link machinery with PPC ABI details by synthesizing executable resolver code/data and normalizing relocation records for both final links and relocatable output.
- The target macro block makes this file the concrete backend definition point for multiple PPC32 ELF variants.

Risks and edge cases visible here:
- Instruction rewriting is bit-level and architecture-form-specific; wrong DS/DQ detection or branch delta handling would corrupt opcodes or branch prediction bits.
- PPC476 workaround mutates code and reloc ordering in place; correctness depends on sorted reloc arrays and exact offset arithmetic.
- Dynamic/PLT logic has many mode combinations: PIC vs non-PIC, old/new/VxWorks PLT, IFUNC vs normal function, local vs global symbol.
- `DT_TEXTREL` plus local IFUNC resolver usage is explicitly warned as runtime-segfault-prone.
- GOT bootstrap assumes `_GLOBAL_OFFSET_TABLE_` is defined in linker-created GOT/GOTPLT sections; otherwise it hard-errors.
- VxWorks path has ABI-specific nonstandard `R_PPC_JMP_SLOT` offset semantics and extra relocation streams (`srelplt2`).

Study notes:
- If tracing PPC ELF linking, read this chunk as the “final emission” stage rather than symbol discovery or relocation sizing.
- The `glink` comments are unusually valuable: they document emitted resolver stub instruction sequences for PIC and non-PIC layouts.
- The repeated `elf32-target.h` inclusion pattern is central to how BFD backend variants are instantiated; the surrounding macro state is the real configuration surface.
- The PPC476 workaround is the most delicate logic in this view and worth isolating separately when studying linker-inserted code transformations.
