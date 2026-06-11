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
