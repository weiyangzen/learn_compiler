# Research: sources/binutils-gdb/bfd/elf32-xstormy16.c

Source group: `group-000121-660843203de6`
Grouped report: `Docs/researches/groups/group-000121-660843203de6_research.md`

## `sources/binutils-gdb/bfd/elf32-xstormy16.c`
Purpose: BFD ELF backend support for the `xstormy16` target. It defines relocation semantics, maps generic BFD relocations to target ELF relocations, participates in link-time relaxation, synthesizes low-memory thunk entries for 16-bit function pointers, and wires the target into the generic `elf32-target.h` backend framework.

Important symbols and configuration:
- `xstormy16_elf_24_reloc`: custom handler for `R_XSTORMY16_24`, needed because the 24-bit jump target is stored in a non-contiguous bit layout inside a 32-bit word. It preserves bits `0x0000ff00`, injects low 8 bits directly, and upper 16 bits via shifted placement.
- `xstormy16_elf_howto_table` / `xstormy16_elf_howto_table2`: relocation descriptors for core target relocs plus GNU vtable metadata relocs. These tables define overflow policy, size, masks, PC-relative behavior, and whether relocation is partial-inplace.
- `xstormy16_reloc_map`, `xstormy16_reloc_type_lookup`, `xstormy16_reloc_name_lookup`: bridge generic BFD relocation codes and string names to target `howto` entries.
- `xstormy16_info_to_howto_rela`: decodes ELF relocation type numbers into the correct `howto`; rejects unsupported types with `_bfd_error_handler` and `bfd_error_bad_value`.
- `xstormy16_elf_check_relocs`: pre-scan step. For `R_XSTORMY16_FPTR16`, reserves `.plt` space in 4-byte units for out-of-range function-pointer thunks. Also records vtable inheritance/usage metadata for GC.
- `xstormy16_elf_relax_section`, `xstormy16_relax_plt_check`, `xstormy16_relax_plt_realloc`: relaxation pass that removes unnecessary thunks when final addresses fall within low 64 KiB, then compacts/reassigns `.plt` offsets.
- `xstormy16_elf_early_size_sections`: allocates zeroed `.plt` contents once size is known.
- `xstormy16_elf_relocate_section`: main relocation application path. Special-cases `R_XSTORMY16_24` and `R_XSTORMY16_FPTR16`; all others go through `_bfd_final_link_relocate`.
- Backend macro block: binds this implementation to BFD (`ELF_ARCH`, `ELF_MACHINE_CODE`, `bfd_elf32_bfd_relax_section`, `elf_backend_relocate_section`, etc.), declares RELA-only handling (`elf_backend_rela_normal = 1`), and enables section GC.

Dependencies:
- Core BFD/ELF infrastructure from `bfd.h`, `libbfd.h`, `elf-bfd.h`, and target relocation constants from `elf/xstormy16.h`.
- Uses generic linker helpers/macros such as `_bfd_final_link_relocate`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, `RELOC_AGAINST_DISCARDED_SECTION`, `bfd_elf_gc_record_vtinherit`, and `elf_link_hash_traverse`.
- Depends on BFD section/symbol allocation and lifecycle APIs (`bfd_make_section_anyway_with_flags`, `bfd_set_section_alignment`, `bfd_alloc`, `bfd_zalloc`, `bfd_elf_get_elf_syms`).

Integration role:
- This file is the target-specific layer between generic ELF linking and xstormy16 instruction/addressing rules.
- The standout target behavior is 16-bit function pointers that may need linker-generated low-memory `jmpf` trampolines in `.plt`; unlike conventional ELF PLT use, this is a range-extension/thunk mechanism, not dynamic linking logic in the usual sense.
- GC integration ignores GNU vtable metadata relocations for ordinary marking and instead records them explicitly during `check_relocs`.

Risks:
- The `R_XSTORMY16_24` encoding/decoding logic is easy to break because its storage is non-linear; incorrect mask/shift changes would silently corrupt jump targets.
- `xstormy16_relocate_section` indexes `xstormy16_elf_howto_table` directly with `ELF32_R_TYPE(rel->r_info)` before switch handling; unsupported/non-core relocation types would be unsafe if they reached this path unexpectedly.
- `.plt` thunk bookkeeping overloads the low bit of `plt.offset` as a “filled” marker (`*plt_offset |= 1`), so callers must consistently mask with `& -2`; this is compact but subtle.
- Relaxation correctness depends on final section VMA/output offsets. If relaxation is skipped or ordering assumptions change, `R_XSTORMY16_FPTR16` can assert due to mismatched thunk allocation/deallocation.
- `xstormy16_elf_finish_dynamic_sections` only asserts nonzero thunk words, so validation is minimal and debug-only.

Study notes:
- Read `R_XSTORMY16_FPTR16` as the key design point: first reserve potential thunks in `check_relocs`, optionally delete them in `relax_section`, then emit actual `jmpf` bodies lazily during relocation.
- The target uses RELA semantics throughout, even when an input section conceptually behaves like REL; addends are expected in `r_addend`.
- `howto` table fields matter here: `partial_inplace`, `dst_mask`, `pcrel_offset`, and overflow mode directly define link semantics for each relocation class.
