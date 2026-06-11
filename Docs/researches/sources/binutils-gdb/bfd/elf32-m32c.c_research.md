# Research: sources/binutils-gdb/bfd/elf32-m32c.c

Source group: `group-000108-e497454ac275`
Grouped report: `Docs/researches/groups/group-000108-e497454ac275_research.md`

## `sources/binutils-gdb/bfd/elf32-m32c.c`

Purpose: BFD ELF backend for Renesas M16C/M32C that handles normal relocation, architecture flag merging, and an unusually important linker relaxation pipeline. It also synthesizes low-memory thunk-like `.plt` entries for 16-bit function addresses that cannot directly reach code above 64 KiB.

Important symbols/configuration:
- `m32c_elf_howto_table[]` defines the relocation ABI, including ordinary absolute/PC-relative relocs and three fake relaxation relocs: `R_M32C_RL_JUMP`, `R_M32C_RL_1ADDR`, `R_M32C_RL_2ADDR`.
- `m32c_reloc_map[]`, `m32c_reloc_type_lookup`, `m32c_reloc_name_lookup`, and `m32c_info_to_howto_rela` provide BFD<->ELF relocation mapping.
- `m32c_apply_reloc_24` exists because 24-bit relocations are non-power-of-two sized and cannot safely use the generic end-of-section logic.
- `m32c_elf_check_relocs` reserves `.plt` space for `R_M32C_16` when a 16-bit code pointer may need a jump stub.
- `m32c_elf_relax_section` plus `m32c_elf_relax_delete_bytes` implement instruction shrinking and address/reloc/symbol repair.
- The encoding tables `m16c_addr_encodings`, `m16c_jmpaddr_encodings`, and `m32c_addr_encodings` describe which operand encodings can shrink and by how many bytes.
- ELF flag handling is architecture-specific through `EF_M32C_CPU_MASK`, `m32c_elf_merge_private_bfd_data`, `m32c_elf_set_private_flags`, and `elf32_m32c_machine`.

Dependencies:
- Uses generic ELF relocation application helpers, symbol table accessors, relocation readers, and linker callbacks from BFD.
- Depends on `elf/m32c.h` for relocation numbers and CPU flag bits.
- Uses `libiberty` helpers and `unwrap_hash_lookup` in debug-section wrap scenarios.

Integration role:
- `m32c_elf_relocate_section` handles final relocations and also resolves `R_M32C_16` through `.plt` stubs when targets exceed 16-bit addressable range.
- The `.plt` here is not a dynamic-link PLT; it is a low-memory jump table used to preserve 16-bit code pointers.
- `m32c_elf_check_relocs` allocates potential stub slots early, `m32c_elf_relax_plt_section` later removes unnecessary ones once final addresses fall within low 64 KiB, and `m32c_elf_early_size_sections` allocates section storage.
- Relaxation is iterative: fake RL relocs annotate shrinkable instructions, the linker repeatedly calls `m32c_elf_relax_section`, and byte deletions update relocs plus local/global symbol positions.

Risks:
- Relaxation mutates code bytes, relocation arrays, symbol values, and section sizes in place; correctness depends on `m32c_elf_relax_delete_bytes` updating every affected structure consistently.
- The fake RL reloc protocol packs metadata into `r_addend`; this is compact but brittle and hard to audit without assembler-side context.
- `R_M32C_16` reloc processing assumes `.plt` entries were correctly allocated or deallocated during relaxation; assertions enforce this but also mean layout bugs can abort.
- Debug-only helpers and some manual allocation/free paths indicate older, hand-managed code that is easy to break when changing memory ownership or `keep_memory` behavior.
- Overflow checking is intentionally disabled for some relocs because GCC depends on wraparound behavior.

Study notes:
- The main thing to understand is not ordinary relocation, but relaxation: fake relocs mark opportunities, encoding tables describe shrink targets, and byte deletion propagates through all metadata.
- The backend supports both M16C and M32C by branching in relaxation logic on `elf32_m32c_machine(abfd)`.
- `.plt` means “range-extension thunks” here, not ELF lazy-binding machinery.
