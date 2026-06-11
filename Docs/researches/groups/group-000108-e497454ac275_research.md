## `sources/binutils-gdb/bfd/elf32-lm32.c`

Purpose: BFD ELF backend for LISC/LatticeMico32 32-bit targets, with two target variants emitted from the same file: normal `elf32-lm32` and FDPIC `elf32-lm32fdpic`. It defines relocation semantics, linker hash-table extensions, GOT/PLT/dynamic section handling, GP-relative relocation support, and FDPIC-specific `.rofixup` generation.

Important symbols/configuration:
- `struct elf_lm32_link_hash_table` extends the generic ELF link hash with `sfixup32`, `sdynbss`, `srelbss`, and `relocs32`.
- `lm32_elf_howto_table[]` is the central ABI relocation table, including static relocs (`R_LM32_{8,16,32,HI16,LO16,CALL,BRANCH}`), GOT/GOTOFF relocs, dynamic relocs (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`), and GNU vtable metadata relocs.
- `lm32_reloc_map[]`, `lm32_reloc_type_lookup`, `lm32_reloc_name_lookup`, and `lm32_info_to_howto_rela` bridge BFD reloc codes and ELF relocation IDs.
- `DEFAULT_STACK_SIZE`, `ELF_DYNAMIC_INTERPRETER`, `PLT_ENTRY_SIZE`, and the `PLT0_*` constants parameterize backend output. Notably the LM32 PLT opcode constants are all zero/TODO-like placeholders here.
- `IS_FDPIC`, `create_rofixup_section`, `_lm32fdpic_add_rofixup`, `_lm32fdpic_osec_*` implement FDPIC-specific fixup bookkeeping.
- Backend registration is done twice via `elf32-target.h`: first for standard LM32, then redefined for FDPIC with different max page size and extra hooks.

Dependencies:
- Relies heavily on generic BFD/ELF helpers such as `_bfd_final_link_relocate`, `_bfd_elf_create_got_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_elf_adjust_dynamic_copy`, `RELOC_FOR_GLOBAL_SYMBOL`, and ELF linker section bookkeeping in `elf_link_hash_table`.
- Pulls relocation numbers and flag definitions from `elf/lm32.h`.
- FDPIC behavior depends on program-header inspection via `elf_tdata(...)->phdr` and on the alternate target vector `lm32_elf32_fdpic_vec`.

Integration role:
- `lm32_elf_check_relocs` is the first-pass scanner that decides whether GOT or `.rofixup` sections are needed and counts GOT references.
- `lm32_elf_late_size_sections` allocates GOT/PLT/reloc sections and, for FDPIC, precomputes `.rofixup` size by rescanning input relocs.
- `lm32_elf_relocate_section` performs final relocation, including GP-relative fixups, GOT initialization, FDPIC writable-section checks for `R_LM32_32`, and creation of dynamic relocation entries.
- `lm32_elf_finish_dynamic_symbol` / `lm32_elf_finish_dynamic_sections` materialize PLT/GOT contents, `.rela.*` entries, `.dynamic` tags, and final `.rofixup` invariants.
- `lm32_elf_early_size_sections` and `lm32_elf_fdpic_copy_private_bfd_data` add stack-segment handling for FDPIC outputs.

Risks:
- PLT instruction templates are effectively unimplemented (`PLT0_*` constants are zero; per-symbol PLT filling is marked `TODO`), so dynamic call stubs look incomplete in this visible file.
- `_lm32fdpic_add_rofixup` returns `-1` in a `bfd_vma`; callers appear to ignore the sentinel, so exclusion handling is easy to misuse.
- `.rofixup` sizing is derived from a second scan plus weak-symbol deduplication by name; the logic is fragile and guarded by linker-bug assertions in `finish_dynamic_sections`.
- `R_LM32_32` under FDPIC hard-fails for read-only sections, so script/layout changes can surface late warnings/errors.
- GP assignment depends on linker-created `_gp`; missing `_gp` degrades into dangerous relocation behavior.

Study notes:
- Read this file as three layers: relocation descriptors, first-pass sizing/accounting, then final relocation/output emission.
- FDPIC support is the most non-generic part: track `.rofixup`, GOT writes, and segment writability checks together.
- The duplicated `elf32-target.h` inclusion is the key pattern for understanding how one source defines both standard and FDPIC target vectors.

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

## `sources/binutils-gdb/bfd/elf32-m32r.c`

Purpose: BFD ELF backend for M32R/M32RX/M32R2 with full static and dynamic linking support, including REL/RELA compatibility, GOT/PLT generation, small-data (`.sdata`/`.sbss`/`.scommon`) handling around `_SDA_BASE_`, and special HI16/LO16 relocation pairing logic.

Important symbols/configuration:
- `m32r_elf_howto_table[]` is extensive: legacy REL relocs, RELA relocs, GOT/GOTPC/GOTOFF relocs, PLT relocs, dynamic relocs, and GNU vtable relocs all live in one table.
- `m32r_elf_do_10_pcrel_reloc` and `m32r_elf_10_pcrel_reloc` implement the architecture-specific PC-relative rule that branches are relative to `pc & -4`.
- `m32r_elf_generic_reloc` is a local generic-reloc replacement for partial-inplace cases.
- `struct m32r_hi16` and `_m32r_elf_section_data` cache pending HI16 relocations until the matching LO16 relocation arrives.
- `m32r_elf_scom_section`, `_bfd_m32r_elf_symbol_processing`, and `m32r_elf_add_symbol_hook` implement M32R small common data and automatic `.sdata` / `_SDA_BASE_` support.
- Dynamic-link support uses the usual BFD linker hash table plus M32R-specific helpers like `m32r_elf_adjust_dynamic_symbol`, `allocate_dynrelocs`, `m32r_elf_finish_dynamic_symbol`, and `m32r_elf_finish_dynamic_sections`.
- Backend registration is emitted twice: generic M32R targets with tiny `ELF_MAXPAGESIZE 0x1`, then Linux-branded variants with `0x1000`.

Dependencies:
- Strongly tied to BFD ELF infrastructure for dynamic sections, relocation copying, GOT/PLT sizing, GC hooks, and special-section registration.
- Uses `elf/m32r.h` for relocation numbers, ELF flags, and small-common section IDs.
- Depends on ELF section/header helpers and linker callback/reporting paths throughout.

Integration role:
- `m32r_elf_check_relocs` is the first-pass driver: it creates GOT state on demand, marks symbols needing PLT or GOT entries, accumulates dynamic relocation counts, and records vtable metadata for GC.
- `m32r_elf_relocate_section` is the core final-link routine, handling both old REL-style and RELA-style encodings, dynamic-reloc emission for PIC links, GOT/PLT address rewriting, HI16/LO16 pairing, and `_SDA_BASE_`-relative relocation validation.
- `m32r_elf_create_dynamic_sections`, `m32r_elf_late_size_sections`, `m32r_elf_finish_dynamic_symbol`, and `m32r_elf_finish_dynamic_sections` implement ELF shared-library machinery in the standard BFD pattern.
- `m32r_elf_object_p`, `m32r_elf_final_write_processing`, and merge/print flag hooks keep file-level ISA selection synchronized with ELF `e_flags`.

Risks:
- The backend supports both historic REL and newer RELA models in one codepath; the `use_rel` split and mixed addend handling are subtle and easy to regress.
- HI16/LO16 relocation correctness depends on ordered reloc streams and per-section pending-state cleanup; leaked or mismatched state would corrupt addresses.
- Small-data relocation handling is strict: `R_M32R_SDA16*` must target `.sdata`, `.sbss`, or `.scommon`, otherwise linking warns/fails.
- The dynamic relocation path has many symbol-state predicates (`forced_local`, `symbolic`, `def_regular`, `dynindx`, PIC/non-PIC); behavior changes can be nonlocal.
- `m32r_elf_sda16_reloc` for the old-style reloc path still aborts if called directly, signaling an incomplete or intentionally unreachable path.

Study notes:
- This file is best read in layers: relocation primitives, small-data model, dynamic-link machinery, then backend registration.
- The HI16/LO16 deferred-relocation list and `_SDA_BASE_` handling are the main architecture-specific mechanisms beyond ordinary GOT/PLT support.
- Comparing `m32r_elf_relocate_section` with the LM32 backend is useful: both follow generic BFD ELF linker structure, but M32R adds much more legacy-compatibility and small-data logic.
