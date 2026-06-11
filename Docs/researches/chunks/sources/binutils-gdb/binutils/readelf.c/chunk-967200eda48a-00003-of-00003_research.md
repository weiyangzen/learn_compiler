## `sources/binutils-gdb/binutils/readelf.c` (partial chunk)

This chunk is the back half of `readelf`’s ELF inspection engine. It is mostly output-side logic: decoding architecture-specific object attributes, dumping GOT/PLT state, parsing ELF notes, handling archives/thin archives, opening/closing files, and driving the full per-file workflow from `main()` down through `process_file()`, `process_archive()`, and `process_object()`.

- Purpose:
  - Decode and print ELF metadata that is not covered by generic header/section readers: arch attributes (`process_attributes`, `process_attributes_v2`), MIPS-specific ABI/GOT structures (`process_mips_specific`), `.got*` contents with relocation annotations (`process_got_section_contents`), ELF notes (`process_notes_at`, `process_note`, `print_gnu_note`, `print_core_note`, etc.), and archive member traversal (`process_archive`).
  - Provide the top-level control flow for the standalone `readelf` executable (`main`, `process_file`, `open_file`, `get_file_header`, `free_filedata`).

- Important symbols and configuration:
  - Attribute decoders:
    - `display_msp430_attribute`, `display_msp430_gnu_attribute`, `display_riscv_attribute`, `display_csky_attribute`.
    - AArch64 v2 attribute pipeline: `known_subsections`, `oav2_identify_subsection`, `oav2_identify_tag`, `elf_parse_attrs_subsection_v2`, `process_attributes_v2`, `display_aarch64_attribute`.
    - Generic attribute drivers: `process_attributes`, `display_public_gnu_attributes`, `display_generic_attribute`, `process_arch_specific`.
  - MIPS/GOT:
    - `process_mips_specific`, `print_mips_got_entry`, `print_mips_pltgot_entry`, `print_mips_ases`, `print_mips_isa_ext`, `get_mips_reg_size`.
    - `process_got_section_contents` and `display_elf_relocation_at` connect raw GOT entries to already-collected relocation records.
  - Notes:
    - Type-name helpers: `get_note_type`, `get_gnu_elf_note_type`, `get_*_note_type` for V850, FreeBSD, NetBSD, OpenBSD, QNX, IA64/VMS, SystemTap, AMDGPU.
    - Printers/decoders: `print_gnu_property_note`, `print_gnu_note`, `print_core_note`, `print_stapsdt_note`, `print_v850_note`, `print_qnx_note`, `print_amdgpu_note`.
    - GNU build-attribute support is stateful: `ba_cache`, `get_symbol_for_build_attribute`, `print_gnu_build_attribute_name`, `print_gnu_build_attribute_description`.
    - Section/segment walkers: `process_notes_at`, `process_note_sections`, `process_corefile_note_segments`, `process_notes`.
  - File/archive lifecycle:
    - `get_file_header` sets `byte_get`/`byte_put` and `is_32bit_elf` from `e_ident`.
    - `free_filedata`, `close_file`, `open_file`, `open_debug_file`.
    - `process_object` is the main pipeline for one ELF object; `process_archive` iterates regular and thin archives; `process_file` dispatches archive vs ELF; `main` parses args and loops files.
  - Build/config knobs visible in this chunk:
    - Runtime globals: `do_arch`, `do_notes`, `do_got_section_contents`, `do_wide`, `do_follow_links`, `process_links`, `show_name`, `check_all`.
    - Compile-time guards: `HAVE_MSGPACK` for AMDGPU metadata decoding, `SUPPORT_DISASSEMBLY` for disassembler callbacks.

- Dependencies and integration role:
  - This code depends heavily on helpers/types defined earlier in `readelf.c` or adjacent binutils headers: `Filedata`, `Elf_Internal_*` structs, `READ_ULEB`, `BYTE_GET`, `byte_get`, `get_data`, `get_section_contents`, `find_section*`, `print_symbol_name`, `print_vma`, `apply_relocations`, `slurp_rel[a]_relocs`, `load_separate_debug_files`, and many ELF/ABI constants.
  - Integration-wise, this is the final reporting/orchestration layer for the tool. Earlier code populates `Filedata`; this chunk decides what else to load, how to interpret it per architecture/owner, and how to present it.

- Risks visible in the chunk:
  - `process_got_section_contents` defines 64-bit GOT entries as `struct got64 { unsigned char bytes[4]; }`, then reads them with `BYTE_GET`; if `BYTE_GET` uses `sizeof(field)`, this would truncate 64-bit GOT values.
  - `print_gnu_build_attribute_description` uses static state (`global_offset/global_end/func_offset/func_end`) and does not visibly reset it per file, so cross-file runs could leak previous note ranges into later output.
  - `process_object` mutates global mode flags (`do_unwind`, `do_version`, `do_dump`, `do_arch`, `do_syms`, `do_dyn_syms`, `do_reloc`) after failures; if multiple files are processed in one invocation, one damaged file can affect later files.
  - Much of the parser is pointer/length arithmetic over hostile input. The code adds many corruption checks, but this remains the highest-risk surface for off-by-one and truncation bugs.
  - Archive handling is complex, especially thin archives plus nested archives; name/origin bookkeeping is a likely regression area.

- Study notes:
  - Read `process_object` first to understand the execution order; almost every other function in the chunk hangs off that pipeline.
  - For attributes, compare `process_attributes` vs `process_attributes_v2`: the former is old subsection/tag decoding, the latter is named-subsection/object-attributes v2 decoding.
  - For notes, `process_notes_at` is the generic walker and `process_note` is the dispatch table; the individual `print_*_note` functions are mostly format-specific leaf decoders.
  - For MIPS, `process_mips_specific` combines three concerns: ABI flags, SGI/MIPS dynamic metadata, and GOT/PLT table dumping.
  - `main` is thin; most CLI behavior is driven by globals set by `parse_args`, then consumed throughout this chunk.
