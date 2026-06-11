# Research: sources/binutils-gdb/bfd/elf32-msp430.c

Source group: `group-000112-287fda19b4ad`
Grouped report: `Docs/researches/groups/group-000112-287fda19b4ad_research.md`

## `sources/binutils-gdb/bfd/elf32-msp430.c`

Purpose: BFD ELF backend for MSP430/MSP430X 32-bit ELF objects. It defines relocation metadata and relocation execution, object attribute merging, machine/flag translation, TI-compat target variants, and MSP430-specific linker relaxation that can both grow and shrink branch sequences.

Important symbols/configuration:
- `elf_msp430_howto_table[]` and `elf_msp430x_howto_table[]`: core relocation descriptors (`HOWTO`) for classic MSP430 and MSP430X encodings. They encode size, bit width, PC-relative behavior, overflow policy, and handler function.
- `msp430_reloc_map[]` / `msp430x_reloc_map[]`: map generic BFD reloc codes to ELF relocation numbers.
- `uses_msp430x_relocs(abfd)`: key mode switch; selects MSP430X relocation semantics based on machine type or TI target vector.
- `msp430_info_to_howto_rela`, `bfd_elf32_bfd_reloc_type_lookup`, `bfd_elf32_bfd_reloc_name_lookup`: glue from ELF/BFD relocation identifiers to `reloc_howto_type`.
- `msp430_final_link_relocate(...)`: main relocation executor. Handles special cases such as `SYM_DIFF`, ULEB128 relocation pairs, mixed REL/RELA handling for MSP430X, many hand-coded 10/16/20-bit field pack/unpack paths, and fallback to `_bfd_final_link_relocate`.
- Relaxation machinery:
  - `rcode[]`: table-driven shrink patterns for replacing multiword branch sequences with shorter encodings.
  - `msp430_elf_relax_section(...)`: scans relocations twice, first for code growth when 10-bit branches overflow, then for shrinking relaxable/absolute branches back into shorter encodings.
  - `msp430_elf_relax_delete_bytes`, `msp430_elf_relax_add_words`, `msp430_elf_relax_adjust_locals`, `msp430_elf_symbol_address_p`: rewrite section contents, reloc offsets, and symbol values/sizes consistently.
- ABI/object metadata:
  - `bfd_elf_msp430_final_write_processing` and `elf32_msp430_object_p`: translate between BFD machine IDs and ELF `e_flags`.
  - `elf32_msp430_merge_msp430_attributes`: enforces compatible ISA/code-model/data-model/object-attribute combinations across linked inputs.
  - `elf32_msp430_eh_frame_address_size`: chooses 2-byte vs 4-byte EH frame address size from code model.
- Backend macros near the end configure this file as two ELF targets via `elf32-target.h`: normal standalone MSP430 and a TI-compiler-compatible variant with different OSABI/special sections.

Dependencies:
- Heavy use of BFD/ELF internals from `bfd.h`, `libbfd.h`, `elf-bfd.h`, `elf/msp430.h`.
- Depends on linker callback/reporting macros such as `RELOC_FOR_GLOBAL_SYMBOL`, `RELOC_AGAINST_DISCARDED_SECTION`, `_bfd_error_handler`, `_bfd_final_link_relocate`.
- TI compatibility is wired through `msp430_elf32_ti_vec` and `msp430_ti_elf_special_sections`.

Integration role:
- This is the target backend that lets the generic BFD linker understand MSP430 ELF relocation records, rewrite instruction encodings during relaxation, validate MSPABI/GNU attributes, and emit/read correct machine flags and special sections.
- The dual inclusion of `elf32-target.h` produces two related target vectors from the same implementation: the standard target and a TI-flavored variant.

Risks:
- `msp430_final_link_relocate` is large and highly stateful; `sym_diff_section`/`sym_diff_value` are static cross-call state and rely on strict relocation ordering.
- REL vs RELA coexistence is explicitly described as awkward; MSP430X accepts both, but some relocations assume RELA-only semantics (`R_MSP430_ABS_HI16`).
- Relaxation mutates section contents, reloc arrays, local/global symbol values, and function sizes in place; off-by-one or missed-symbol updates would corrupt debug info or branch targets.
- Several relocations hand-pack discontiguous bitfields into instruction words; correctness depends on exact opcode layout.
- Warning/overflow behavior differs across relocations and may depend on linker optimization flags.

Study notes:
- Read this file in three passes: relocation tables/maps, `msp430_final_link_relocate`, then `msp430_elf_relax_section`.
- The MSP430X path is not just “more relocations”; it also changes accepted relocation container format and instruction field layouts.
- The attribute merge logic is important for ABI correctness, especially large code/data models and lower-memory-only GNU region constraints.
- The second `elf32-target.h` inclusion is a standard BFD pattern for generating multiple target vectors from one backend body.
