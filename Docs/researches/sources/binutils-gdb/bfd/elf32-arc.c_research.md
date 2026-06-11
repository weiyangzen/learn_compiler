# Research: sources/binutils-gdb/bfd/elf32-arc.c

Source group: `group-000100-51a8f22d89f3`
Grouped report: `Docs/researches/groups/group-000100-51a8f22d89f3_research.md`

## `sources/binutils-gdb/bfd/elf32-arc.c`
Purpose: full 32-bit ARC ELF backend for BFD, covering relocation semantics, GOT/PLT management, ARC object attributes, dynamic linking, relaxation, core-note parsing, and target registration for both little- and big-endian ARC ELF.

Important symbols/configuration:
- Target/backend identity is declared near the end: `TARGET_LITTLE_NAME`, `TARGET_BIG_NAME`, `ELF_ARCH`, `ELF_MACHINE_CODE`, `ELF_MACHINE_ALT1`, `ELF_MAXPAGESIZE`, plus many `elf_backend_*` hook macros.
- Relocation metadata is generated from `elf/arc-reloc.def` into:
  - `enum howto_list`
  - `elf_arc_howto_table`
  - `howto_table_lookup`
  - `reloc_type_to_name`
  - `get_replace_function`
- `arc_elf_howto_init` derives `pc_relative` and `dst_mask` from relocation formulas embedded in `arc-reloc.def`.
- `struct arc_relocation_data` is the per-relocation working set used by `arc_do_relocation`.
- `struct elf_arc_link_hash_entry` extends ELF link-hash entries with `got_ents`; `struct elf_arc_link_hash_table` wraps the base ELF hash table.
- Endianness helpers `bfd_get_32_me`, `bfd_put_32_me`, and `middle_endian_convert` handle ARC’s middle-endian instruction/data cases.
- Backend policy flags matter for ABI/output shape: `elf_backend_want_got_plt`, `elf_backend_plt_readonly`, `elf_backend_rela_plts_and_copies_p`, `elf_backend_got_header_size`, RELA-only use, non-execstack default.

Dependencies:
- Core ELF/BFD interfaces from `bfd.h`, `libbfd.h`, `elf-bfd.h`.
- ARC ISA/reloc/attribute definitions from `elf/arc.h`, `opcode/arc.h`, `opcode/arc-func.h`, `opcode/arc-attrs.h`, `arc-plt.h`, and included local helper `arc-got.h`.
- Dynamic linker section creation and symbol/reloc helpers come from generic ELF backend services such as `_bfd_elf_make_dynamic_reloc_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_elf_adjust_dynamic_copy`, and `RELOC_FOR_GLOBAL_SYMBOL`.

Integration role:
- `arc_elf_merge_private_bfd_data`, `arc_elf_object_p`, and `arc_elf_final_write_processing` coordinate ARC ELF identity across input objects and output files.
- `elf_arc_check_relocs` performs early relocation classification, PIC legality checks, PLT/GOT need marking, and dynamic relocation section sizing.
- `elf_arc_relocate_section` is the central final-link relocation engine: symbol resolution, discarded-section cleanup, GOT/TLS relocation fixups, dynamic relocation emission, and actual instruction/data patching via `arc_do_relocation`.
- `elf_arc_adjust_dynamic_symbol`, `elf_arc_finish_dynamic_symbol`, and `elf_arc_finish_dynamic_sections` build runtime-linker structures: PLT entries, GOT contents, `.rela.plt`, copy relocs, and `.dynamic` tags.
- `arc_elf_relax_section` performs a visible relaxation: local `R_ARC_GOTPC32` can be rewritten to `R_ARC_PC32` with instruction patching.
- `elf32_arc_grok_prstatus` adds Linux/ARC core-dump `.reg` pseudo-section support.
- ARC object attributes are parsed/merged by `elf32_arc_obj_attrs_arg_type`, `elf32_arc_obj_attrs_handle_unknown`, and especially `arc_elf_merge_attributes`.

Risks:
- Heavy macro-generation and formula-driven relocation logic make the file hard to audit; correctness depends on consistency between `arc-reloc.def`, replacer functions, and overflow policy.
- Many ABI/layout assumptions are hard-coded: Linux core-note offsets, GOT header size `12`, PLT/GOT entry formats, and ARC attribute tag meanings.
- Attribute merge logic is complex and policy-heavy; CPU/ISA compatibility errors depend on string parsing (`arc_extract_features`) and conflict tables.
- State leakage risk: `arc_elf_merge_private_bfd_data` uses `static unsigned short mach_obfd`, which is process-global state inside the function rather than obviously per-link state.
- Relaxation mutates both relocation records and instruction encodings; incorrect opcode masking would produce silent codegen corruption.
- Some comments mark duplicated or uncertain logic (`TODO`, “Need to validate”, “Verify this condition”), especially around global symbol relocation and GOT handling.

Study notes:
- The file is best understood in layers: relocation metadata setup, link-hash/GOT bookkeeping, section relocation, dynamic symbol/section finishing, then backend registration.
- `elf/arc-reloc.def` is central; many behaviors are synthesized from it rather than handwritten per relocation.
- `arc-got.h` is also central because GOT entry tracking and TLS GOT relocation flows are delegated there.
- For ABI/toolchain research, the most consequential paths are `arc_elf_merge_attributes`, `elf_arc_check_relocs`, `elf_arc_relocate_section`, `elf_arc_finish_dynamic_symbol`, and `elf_arc_finish_dynamic_sections`.
