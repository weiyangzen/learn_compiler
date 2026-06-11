# Research: sources/binutils-gdb/bfd/elf32-nds32.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf32-nds32.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-nds32.c/chunk-9019319c8a96-00001-of-00002_research.md` |
| 2 | 262144-418953 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-nds32.c/chunk-9019319c8a96-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9019319c8a96-00001-of-00002`

## `sources/binutils-gdb/bfd/elf32-nds32.c` (partial chunk 1/2)

Purpose: this is the NDS32 32-bit ELF backend for BFD/ld. In the visible half it defines relocation semantics, GOT/PLT/TLS handling, dynamic section creation/finalization, ELF flag merging, core-note decoding, and instruction-width conversion utilities used by NDS32 relaxation/compression.

Important symbols/configuration:
- Reloc plumbing:
  - `nds32_elf_howto_table[]` and `nds32_elf_relax_howto_table[]` are the central ABI tables for normal and relaxation-only relocations.
  - `nds32_reloc_map[]` maps generic `BFD_RELOC_*` codes to NDS32 ELF reloc numbers.
  - Custom handlers include `nds32_elf_9_pcrel_reloc`, `nds32_elf_hi20_reloc`, `nds32_elf_lo12_reloc`, `nds32_elf_generic_reloc`, `nds32_elf_ignore_reloc`.
- Backend state/data:
  - `struct elf_nds32_link_hash_entry` extends ELF symbol hash entries with `tls_type` and `offset_to_gp`.
  - `struct elf_nds32_obj_tdata` stores per-object local GOT/TLS bookkeeping, relax-group state, header size, GP offsets.
  - `struct _nds32_elf_section_data` adds per-section `nds32_hi20_list` state so HI20/LO12 relocation pairs can be resolved later.
- ABI/codegen constants:
  - PLT/GOT templates: `PLT_ENTRY_*`, `PLT0_*`, `PLT_PIC_ENTRY_*`, `PLT_ENTRY_SIZE`, `PLT_HEADER_SIZE`.
  - TLS categories: `enum elf_nds32_tls_type`.
  - ISA/machine selection: `MACH_V1/V2/V3/V3M`, `nds32_elf_object_p`, `nds32_elf_final_write_processing`.
  - Dynamic loader path: `ELF_DYNAMIC_INTERPRETER`.
- Relaxation/compression helpers:
  - Stable reloc sorting via `nds32_insertion_sort` and `compar_reloc`.
  - 32-bit/16-bit instruction conversion: `bfd_elf_nds32_convert_32_to_16`, `bfd_elf_nds32_convert_16_to_32`, plus `*_alu1`, `*_alu2`, and `special_convert_32_to_16`.

Dependencies:
- BFD/ELF linker internals: `bfd.h`, `bfdlink.h`, `elf-bfd.h`, `libbfd.h`.
- NDS32 ABI/opcode definitions: `elf/nds32.h`, `opcode/nds32.h`, `elf32-nds32.h`, `opcode/cgen.h`, `../opcodes/nds32-opc.h`.
- The file relies heavily on generic ELF backend helpers such as `_bfd_elf_*`, relocation swapping, link-hash traversal, and GC/vtable utilities.

Integration role:
- Provides core backend hooks used by the linker/BFD lifecycle:
  - object/section hooks: `nds32_elf_mkobject`, `nds32_elf_new_section_hook`, `nds32_elf_free_cached_info`
  - reloc lookup/howto binding: `bfd_elf32_bfd_reloc_*`, `nds32_info_to_howto[_rel]`
  - link-time relocation scan/apply: `nds32_elf_check_relocs`, `nds32_elf_relocate_section`
  - dynamic linking: `nds32_elf_create_dynamic_sections`, `nds32_elf_late_size_sections`, `nds32_elf_finish_dynamic_symbol`, `nds32_elf_finish_dynamic_sections`
  - ELF flag compatibility/printing: `nds32_elf_merge_private_bfd_data`, `nds32_elf_set_private_flags`, `nds32_elf_print_private_bfd_data`
  - GC/corefile support: `nds32_elf_gc_mark_hook`, `nds32_elf_grok_prstatus`, `nds32_elf_grok_psinfo`
- It is effectively the NDS32 ABI policy layer inside BFD: symbol placement, small-data base computation, GOT/PLT layout, TLS model lowering, and instruction relaxability all converge here.

Risks and sharp edges visible in this chunk:
- Many hard failure paths remain:
  - `nds32_elf_sda15_reloc` unconditionally `abort()`s for final relocation.
  - several TLS-desc/model-conversion paths end in `BFD_ASSERT(0)`.
  - `patch_tls_desc_to_ie` prints to stdout and asserts on unsupported patterns.
- Global mutable state is process-wide, not per-BFD:
  - `got_size`, `is_SDA_BASE_set`, `check_start_export_sym`, `sda_rela_sec`, `cur_arch`, `cur_mach`, `nds32_vec_size`.
  - This is fragile for reentrancy, multi-object interleaving, and long-lived tooling.
- TLS handling is complex and partially transitional:
  - `get_tls_type`, `allocate_dynrelocs`, `nds32_elf_relocate_section`, and trampoline generation coordinate several models (`LE/IE/IEGP/DESC`), with visible workaround comments and incomplete conversions.
- HI20/LO12 pairing depends on relocation ordering and deferred section-local state; incorrect assembler ordering or duplicated relocs can corrupt results.
- The file mixes modern RELA-style handling with legacy relocation paths; comments explicitly call out uncertainty and duplicated assembler/linker responsibilities.
- Small-data base synthesis (`nds32_elf_final_sda_base`) is heuristic and section-order-sensitive.

Study notes:
- Read this file as several subsystems:
  1. relocation ABI tables and lookup
  2. legacy reloc special cases (`9_PCREL`, `HI20/LO12`, SDA)
  3. GOT/PLT/TLS allocation and emission
  4. ELF flag/object compatibility
  5. instruction compression/relaxation helpers
- The most important execution path in this chunk is `nds32_elf_check_relocs` -> `allocate_dynrelocs`/section sizing -> `nds32_elf_relocate_section` -> `nds32_elf_finish_dynamic_symbol`/`nds32_elf_finish_dynamic_sections`.
- The instruction conversion code is ABI-relevant because relaxation can rewrite machine code width and addressing forms, especially around GP/FP/small-data access.
- This is only the first half of the file; several referenced helpers are declared but not yet shown, and the final function `calculate_memory_address` is truncated here.

### Chunk 2: `chunk-9019319c8a96-00002-of-00002`

## `sources/binutils-gdb/bfd/elf32-nds32.c`
This chunk is the NDS32 ELF backend’s relaxation core in BFD. It rewrites instruction sequences and relocation records in-place to shrink long calls/jumps, convert 32-bit instructions to 16-bit forms, fold SDA/GP-relative accesses, compact deleted bytes, and normalize TLS relocation models before final relocation. The visible control point is `nds32_elf_relax_section`, which reads relocations/section contents/symbols, applies many target-specific relaxers, records removed byte ranges, then rewrites relocations/symbol values and physically compacts section contents.

Important symbols and configuration:
- `nds32_elf_relax_section` is the main pass driver; it is gated on final links, code sections, reloc presence, and section alignment.
- `nds32_elf_relax_longcall{1..6}` / `nds32_elf_relax_longjump{1..7}` implement pattern-specific sequence shortening by changing opcodes plus reloc kinds such as `R_NDS32_25_PCREL_RELA`, `R_NDS32_17_PCREL_RELA`, `R_NDS32_INSN16`, `R_NDS32_NONE`.
- `nds32_elf_relax_loadstore`, `nds32_elf_relax_lo12`, `nds32_elf_relax_ptr`, `nds32_elf_relax_flsi` cover small-data/GP/TLS-adjacent and pointer-based relaxations.
- `nds32_relax_adjust_label`, `is_convert_32_to_16`, `nds32_elf_write_16`, `is_16bit_NOP` manage post-pass instruction contraction and label alignment using `R_NDS32_LABEL` and `R_NDS32_INSN16`.
- `nds32_elf_blank` plus helpers (`insert_*`, `calc_*`, `nds32_elf_relax_delete_blanks`) model deleted ranges and are responsible for offset/symbol/addend fixups and final `memmove` compaction.
- Global/static policy state matters: `sdata_range`, `sdata_init_range`, `is_SDA_BASE_set`, `blank_free_list`, and static state inside `nds32_elf_relax_guard` and relax-group unification.
- Target option ingress is `bfd_elf32_nds32_set_target_option`, which populates per-link flags like `relax_fp_as_gp`, `hyper_relax`, `tls_desc_trampoline`, and `load_store_relax`.

Dependencies and integration role:
- Heavily coupled to BFD/ELF internals: `_bfd_elf_link_read_relocs`, `elf_symtab_hdr`, `elf_sym_hashes`, `bfd_section_from_elf_index`, `bfd_getb16/32`, `bfd_putb16/32`, `bfd_get_full_section_contents`, `bfd_elf_get_elf_syms`, `_bfd_error_handler`.
- Relies on many NDS32-specific helpers/macros defined elsewhere in the file or backend headers: `calculate_offset`, `calculate_memory_address`, `bfd_elf_nds32_convert_32_to_16`, `special_convert_32_to_16`, `turn_insn_to_sda_access`, `nds32_elf_final_sda_base`, `get_tls_type`, opcode/field macros like `N32_OP6`, `N32_RT5`, `INSN_JAL`, `NDS32_NOP16`.
- TLS conversion logic (`nds32_elf_unify_tls_model`) groups relocations by `R_NDS32_RELAX_GROUP`, rewrites DESC/IEGP/IE/LE models, and mutates instructions to match the chosen effective TLS access model.
- The backend registration block at the end wires this file into generic ELF32 target hooks (`bfd_elf32_bfd_relax_section`, `elf_backend_relocate_section`, `elf_backend_special_sections`, etc.), so this chunk is on the critical path for NDS32 linking.

Risks:
- Correctness depends on relocations being sorted by `r_offset`; several helpers assume it, and only some paths explicitly sort.
- Many transforms mutate both contents and relocation arrays in-place with shared cached buffers; pass ordering mistakes can corrupt later reasoning.
- Static cross-pass state in `nds32_elf_relax_guard`, relax-group biasing, and free-list reuse is non-reentrant and potentially fragile across multiple sections/objects.
- Byte deletion is high risk: `nds32_elf_relax_delete_blanks` adjusts local/global symbol values, function sizes, DIFF/ULEB128 encodings, section-local addends, and then compacts raw bytes. Any missed relocation class can silently desynchronize debug/reloc data.
- TLS model rewriting is group-based and partial-view-sensitive; malformed or missing `R_NDS32_RELAX_GROUP`/pattern relocations fall back to warnings or asserts.
- There appear to be suspicious pointer/int update sites in visible code, e.g. `insn_len += 2` inside some relaxers instead of `*insn_len += 2`, worth checking against upstream behavior.

Study notes:
- Read this chunk as three layers: pattern recognizers/re-writers, blank tracking/compaction, then orchestration in `nds32_elf_relax_section`.
- The addend is overloaded as a metadata channel: sequence length bits, conversion flags, optimize flags, relax-region markers, and relax-group ids.
- For understanding a specific relaxer, trace: find companion relocs by offset, compute target distance/address, check conservative range, rewrite opcode, rewrite reloc types, optionally insert NOP16 placeholders, then let blank deletion remove dead bytes later.
- The fp-as-gp logic is a secondary optimizer on top of SDA relaxation: it profiles GP-relative accesses in marked regions, chooses an `_FP_BASE_` window, marks candidate instructions via `R_NDS32_INSN16_FP7U2_FLAG`, and can later remove unused FP-base setup code.
- The file end defines two target variants (`elf32-nds32*` and `elf32-nds32*-linux`) via repeated `elf32-target.h` inclusion with different macro settings.
