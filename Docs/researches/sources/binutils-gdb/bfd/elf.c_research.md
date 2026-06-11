# Research: sources/binutils-gdb/bfd/elf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf.c/chunk-0d4839a8b962-00001-of-00002_research.md` |
| 2 | 262144-413137 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf.c/chunk-0d4839a8b962-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0d4839a8b962-00001-of-00002`

## `sources/binutils-gdb/bfd/elf.c` (partial)

**Purpose**
This chunk is the generic ELF “engine room” for BFD. It handles:
- byte swapping between external ELF structs and BFD’s internal forms
- string/symbol table loading and validation
- section creation from ELF section/program headers
- section groups, reloc-section wiring, and special-section classification
- dynamic symbol reconstruction from `PT_DYNAMIC`
- ELF output layout: section numbering, segment mapping, file offsets, program headers, and final writing

It is shared infrastructure for readers, writers, linkers, `objcopy`/`strip`, and core-file handling, with target-specific behavior delegated through backend hooks.

**Important symbols and configuration**
- Swap helpers: `_bfd_elf_swap_verdef_*`, `_verdaux_*`, `_verneed_*`, `_vernaux_*`, `_versym_*`.
- Hashing: `bfd_elf_hash` and `bfd_elf_gnu_hash` must match ELF/`DT_GNU_HASH` ABI exactly.
- Object setup: `bfd_elf_allocate_object`, `bfd_elf_make_object`, `bfd_elf_mkcorefile`.
- String/symbol loading: `bfd_elf_get_str_section`, `bfd_elf_string_from_elf_section`, `bfd_elf_get_elf_syms`.
- Section/group handling: `_bfd_elf_make_section_from_shdr`, `_bfd_elf_setup_sections`, `process_sht_group_entries`, `bfd_section_from_shdr`.
- Dynamic reconstruction: `_bfd_elf_get_dynamic_symbols`, `_bfd_elf_get_section_from_dynamic_symbol`.
- Layout/writing: `assign_section_numbers`, `bfd_elf_map_sections_to_segments`, `assign_file_positions_for_load_sections`, `assign_file_positions_for_non_load_sections`, `_bfd_elf_write_object_contents`.
- Special-section tables: `special_sections_*` and `_bfd_elf_get_sec_type_attr` encode default ELF types/flags for names like `.text`, `.dynamic`, `.rel*`, `.gnu.hash`, `.zdebug_*`.
- Key flags/features:
  - compression/decompression: `BFD_COMPRESS`, `BFD_DECOMPRESS`, `BFD_COMPRESS_GABI`, `BFD_COMPRESS_ZSTD`
  - segment policies: `D_PAGED`, `PT_GNU_RELRO`, `PT_GNU_STACK`, `PT_GNU_EH_FRAME`, `PT_GNU_SFRAME`, `PT_TLS`
  - section flags: `SHF_GROUP`, `SHF_LINK_ORDER`, `SHF_GNU_MBIND`, `SHF_GNU_RETAIN`, `SHF_COMPRESSED`
  - linker options via `bfd_link_info`: `relro`, `separate_code`, `load_phdrs`, `maxpagesize`, `commonpagesize`, `stacksize`, `enable_dt_relr`

**Dependencies and extension points**
- Heavy dependencies on BFD core headers: `bfd.h`, `bfdlink.h`, `libbfd.h`, `elf-bfd.h`.
- Uses backend vtables per target via `get_elf_backend_data(abfd)` and `bed->s`, for:
  - struct sizes (`sizeof_sym`, `sizeof_dyn`, `sizeof_phdr`, etc.)
  - endian swap routines
  - backend-specific section/segment recognition
  - header rewriting and final emission
- Uses mmap-style helpers (`_bfd_mmap_persistent`, `_bfd_mmap_temporary`) and BFD allocators.
- Conditional support for `zstd`; decompression can hard-fail if BFD was built without it.

**Integration role**
- On input, it turns ELF headers into BFD sections/symbols robustly, including malformed-file defenses.
- On output, it synthesizes ELF headers/sections/segments from BFD sections, preserving ABI-sensitive details where possible.
- It is the bridge between generic BFD objects and target-specific ELF backends, especially during final layout and program-header generation.
- It also supports “salvage” cases like reconstructing `.dynsym`/version tables from `PT_DYNAMIC` when section headers are missing or unusable.

**Risks and sharp edges**
- This file is full of ABI-critical arithmetic: symbol counts, offsets, alignments, `p_vaddr`/`p_paddr`/`sh_offset` relations. Small mistakes can corrupt binaries silently.
- Many paths are defensive against corrupt inputs, but behavior often degrades to warnings and best-effort continuation.
- Dynamic-symbol reconstruction from `DT_HASH`/`DT_GNU_HASH` is complex and architecture-sensitive, especially MIPS `DT_MIPS_XHASH`.
- Segment mapping logic is subtle:
  - executable vs writable separation
  - TLS/TBSS special cases
  - RELRO trimming
  - header inclusion in `PT_LOAD`
  - page-alignment heuristics for copied/rewritten binaries
- Section-group handling depends on circular linked lists and symbol indices; malformed groups can cascade into bad relocation/group metadata.
- Compression logic mutates names (`.debug_*` ↔ `.zdebug_*`) and section contents late in layout, so ordering bugs here are high impact.

**Study notes**
- Best entry points for understanding the file:
  1. `bfd_section_from_shdr` for ELF-reader flow.
  2. `_bfd_elf_make_section_from_shdr` for ELF→BFD section mapping.
  3. `bfd_elf_map_sections_to_segments` plus `assign_file_positions_for_load_sections` for linker/output layout.
  4. `_bfd_elf_write_object_contents` for final emission sequence.
- The file separates two models:
  - section-header driven reading/writing
  - program-header driven runtime layout
- Many “copy” paths (`_bfd_elf_copy_private_*`) exist specifically for `objcopy`/`strip` and do not behave exactly like final linking.
- The chunk ends inside `swap_out_syms`; symbol emission logic is therefore only partially visible here.

### Chunk 2: `chunk-0d4839a8b962-00002-of-00002`

## `sources/binutils-gdb/bfd/elf.c`

This chunk is the core ELF/BFD plumbing for symbol table emission, relocation table exposure, version table parsing, debug/source lookup handoff, ELF core-note decoding/encoding, program-header access, synthetic PLT symbol generation, secondary-relocation handling, and section-content mmap lifecycle. It sits at the generic ELF layer and delegates target-specific behavior through `elf_backend_data` hooks rather than hardcoding per-architecture logic everywhere.

**Important symbols and configuration**
- Symbol table writeout:
  - The opening block builds `.symtab`, `.strtab`, and optional `SHT_SYMTAB_SHNDX` contents from `bfd_get_outsymbols`.
  - It derives `Elf_Internal_Sym` fields from BFD flags like `BSF_SECTION_SYM`, `BSF_GLOBAL`, `BSF_WEAK`, `BSF_GNU_UNIQUE`, `BSF_THREAD_LOCAL`, `BSF_GNU_INDIRECT_FUNCTION`, and section properties like `SEC_THREAD_LOCAL`.
  - Backend hooks shape output via `bed->s->swap_symbol_out`, `bed->elf_backend_get_symbol_type`, `bed->symbol_section_index`, and `bed->elf_backend_name_local_section_symbols`.
- Size/query helpers:
  - `_bfd_elf_get_symtab_upper_bound`, `_bfd_elf_get_dynamic_symtab_upper_bound`, `_bfd_elf_get_reloc_upper_bound`, `_bfd_elf_get_dynamic_reloc_upper_bound` compute bounded allocations and reject truncated or oversized files.
  - `_bfd_elf_canonicalize_symtab`, `_bfd_elf_canonicalize_dynamic_symtab`, `_bfd_elf_canonicalize_reloc`, `_bfd_elf_canonicalize_dynamic_reloc` expose internal ELF data through canonical BFD arrays.
- Versioning:
  - `_bfd_elf_slurp_version_tables` parses `.gnu.version_r` / `.gnu.version_d` or dynamic-table-backed equivalents and materializes `Elf_Internal_Verneed`, `Elf_Internal_Vernaux`, `Elf_Internal_Verdef`, `Elf_Internal_Verdaux`.
  - `default_imported_symver` can synthesize a default version definition from `DT_SONAME`.
- Symbol/debug helpers:
  - `_bfd_elf_make_empty_symbol`, `_bfd_elf_is_local_label_name`, `_bfd_elf_find_nearest_line_with_alt`, `_bfd_elf_find_line`, `_bfd_elf_find_inliner_info`.
  - Local-label detection is heuristic and accepts forms like `.L*`, `..*`, `_.L_*`, and assembler-generated `L<digits><SOH/SOH>` patterns.
- Core-note processing:
  - `elf_parse_notes` is the dispatcher for `PT_NOTE`/note sections.
  - `elfcore_grok_*` functions map note payloads into pseudo-sections like `.reg`, `.reg2`, `.auxv`, `.gdb-tdesc`, and many architecture-specific register sections.
  - `elfcore_write_*` performs the inverse: emitting ELF notes for many OS/ABI/arch note types.
  - Behavior is heavily gated by compile-time feature macros such as `HAVE_PRSTATUS_T`, `HAVE_LWPSTATUS_T`, `HAVE_PSINFO_T`, `USE_MMAP`.
- Other ELF integration points:
  - `bfd_get_elf_phdr_upper_bound` / `bfd_get_elf_phdrs` expose internal program headers.
  - `_bfd_elf_rela_local_sym`, `_bfd_elf_rel_local_sym`, `_bfd_elf_section_offset` adjust relocations and merged-section offsets.
  - `_bfd_elf_get_synthetic_symtab` synthesizes `@plt` symbols from `.rel[a].plt`.
  - `_bfd_elf_final_write_processing` finalizes `EI_OSABI` and string-table flags.
  - Secondary reloc support uses internal pseudo-type `SHT_SECONDARY_RELOC`.
  - `_bfd_elf_mmap_section_contents` and companions manage mmap-backed section buffers.

**Dependencies and integration role**
- Depends on generic BFD services for allocation, error reporting, file I/O, sections, and symbols: `bfd_alloc`, `bfd_malloc`, `bfd_seek`, `bfd_read`, `bfd_get_file_size`, `bfd_make_section_anyway_with_flags`, `bfd_set_error`, `_bfd_error_handler`.
- Depends on ELF-private state accessors/macros like `elf_tdata`, `elf_symtab_hdr`, `elf_section_data`, `elf_elfheader`, `elf_dynsymtab`, `elf_numsections`.
- Uses backend vtables extensively:
  - relocation/symbol swap hooks in `bed->s`
  - line/debug helpers from DWARF1/DWARF2/STABS subsystems
  - target note parsing/writing overrides such as `elf_backend_grok_prstatus`, `elf_backend_grok_psinfo`, `elf_backend_write_core_note`.
- Integrates object-file reading, linker output generation, core-file decoding, and debugger-facing metadata extraction inside a single generic ELF implementation layer.

**Risks**
- Note parsing is offset-heavy and manually bounds-checked; it is defensive, but complexity is high and easy to regress.
- Solaris/FreeBSD/NetBSD/OpenBSD/QNX note handling contains fixed offsets and desc-size dispatch tables; ABI drift would silently reduce usefulness or misparse notes.
- `_bfd_elf_validate_reloc` maps “alien” relocs by `bitsize` and `pc_relative` only, which is a lossy heuristic.
- `_bfd_elf_free_cached_info` and mmap helpers reflect tricky ownership rules (`alloced`, `mmapped_p`, `this_hdr.contents`, `sec->contents`); double-free/stale-pointer bugs are an ongoing maintenance risk.
- Secondary reloc support has an explicit performance warning: writing scans all sections to rediscover matching reloc sections.
- `elfcore_grok_nto_note` uses a static `tid`, so the parser is stateful and not reentrant across concurrent note streams.
- Synthetic `@plt` symbol creation assumes backend `plt_sym_val` and relocation conventions are correct; wrong backend behavior would surface as misleading debugger symbols.

**Study notes**
- Read this chunk as three subsystems sharing one generic ELF state model:
  - symbol/reloc canonicalization for normal object handling,
  - note/core-file decode-encode for debugger and core support,
  - linker/output helpers for final ELF emission.
- The main pattern is: generic ELF code validates structure and iteration, backend hooks provide target semantics.
- When studying a bug here, first classify it as:
  - malformed-input parsing,
  - BFD↔ELF symbol/section translation,
  - OS note ABI mapping,
  - backend hook contract mismatch,
  - section-content ownership/mmap lifecycle.
- The most ABI-sensitive surfaces in this chunk are `.gnu.version*`, core-note payload layouts, PLT synthetic symbols, and secondary reloc serialization.
