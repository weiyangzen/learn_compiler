# Research: sources/binutils-gdb/bfd/elf-eh-frame.c

Source group: `group-000098-86be8b938d22`
Grouped report: `Docs/researches/groups/group-000098-86be8b938d22_research.md`

## `sources/binutils-gdb/bfd/elf-eh-frame.c`

Purpose: linker-side `.eh_frame` / `.eh_frame_hdr` optimizer for BFD ELF backends. It parses CIE/FDE records, prunes discarded-function FDEs, merges equivalent CIEs, rewrites encodings toward PC-relative forms, adjusts symbol/reloc offsets after compaction, and emits either DWARF2 or compact EH headers.

Important symbols/configuration:
- `struct cie`: normalized CIE key material for deduplication, including augmentation data, encodings, personality reference, and initial CFA instructions.
- Byte/LEB/CFA helpers: `read_byte`, `skip_bytes`, `skip_leb128`, `read_uleb128`, `read_sleb128`, `skip_cfa_op`, `skip_non_nops`.
- Encoding helpers: `get_DW_EH_PE_width`, `read_value`, `write_value`, `make_pc_relative`.
- Parsing/collection: `_bfd_elf_parse_eh_frame_entry`, `_bfd_elf_parse_eh_frame`, `_bfd_elf_end_eh_frame_parsing`.
- GC/merge/edit path: `_bfd_elf_gc_mark_fdes`, `find_merged_cie`, `_bfd_elf_discard_section_eh_frame`, `offset_adjust`, `_bfd_elf_eh_frame_section_offset`.
- Emission: `_bfd_elf_write_section_eh_frame_entry`, `_bfd_elf_write_section_eh_frame`, `_bfd_elf_write_section_eh_frame_hdr`, plus default backend hooks `_bfd_elf_eh_frame_address_size`, `_bfd_elf_can_make_relative`, `_bfd_elf_encode_eh_address`.

Dependencies/integration:
- Tightly coupled to BFD ELF internals: `elf_link_hash_table`, `eh_frame_hdr_info`, `eh_frame_sec_info`, `eh_cie_fde`, relocation cookies, section GC hooks, and backend vtable hooks in `elf_backend_data`.
- Uses architecture/backend callbacks for EH pointer size, relative-encoding eligibility, GOT/GP interpretation, hidden-symbol handling, compact EH opcodes/encodings.
- Integrates with linker GC, symbol adjustment, section sizing, final section-content writing, and `.eh_frame_hdr` generation.

Risks:
- Parser is intentionally strict; unknown augmentation chars, unsupported 64-bit `.eh_frame` lengths, malformed CFA streams, or unexpected reloc layouts disable header generation.
- Many offset/size rewrites rely on exact augmentation layout assumptions, especially around `'z'`, `'R'`, `'L'`, `'P'`, and `DW_CFA_set_loc`.
- Architecture-specific handling is partial in places (`DW_EH_PE_datarel`, AArch64 augmentation letters, aligned personality encodings).
- Several comments note limitations: no `octets_per_byte` support, no support for `DW_CFA_set_loc` inside CIE instructions, and incomplete handling of discarded-section reloc filtering.

Study notes:
- Read this as a pipeline: parse input records -> mark live FDEs/CIEs -> compute new offsets -> patch encodings/relocs -> build header tables.
- `removed` means logical deletion during compaction, not immediate physical deletion; actual buffer movement happens later in `_bfd_elf_write_section_eh_frame`.
- Return sentinels from `_bfd_elf_eh_frame_section_offset` are important ABI behavior: `-1` means deleted record, `-2` means runtime reloc no longer needed after PC-relative conversion.
