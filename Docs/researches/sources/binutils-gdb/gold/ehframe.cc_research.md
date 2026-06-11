# Research: sources/binutils-gdb/gold/ehframe.cc

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/ehframe.cc`
Purpose: parses, deduplicates, lays out, and writes `.eh_frame`, plus constructs `.eh_frame_hdr` / `PT_GNU_EH_FRAME` lookup data.

Important symbols/configuration:
- `Eh_frame_hdr` writes the 4-byte header plus optional sorted FDE lookup table.
- `Fde` and `Cie` model parsed frame entries; `Cie` owns associated `Fde`s and supports merge-by-content/personality.
- `Eh_frame` drives parsing (`add_ehframe_input_section`, `read_cie`, `read_fde`), merge mapping, PLT unwind insertion, and final output emission.
- Parsing understands augmentation pieces like `z`, `L`, `R`, `P`; FDE PC decoding uses DWARF `DW_EH_PE_*` encodings.

Dependencies:
- `elfcpp.h`, `dwarf.h`, `symtab.h`, `reloc.h`, `ehframe.h`.
- Integrates with relocation tracking (`Track_relocs`), output sections, and target hooks such as `plt_fde_location()` and `ehframe_datarel_base()`.

Integration role:
- Sits in the link-time unwind pipeline: converts many input `.eh_frame` fragments into a compact merged output and optionally the runtime-searchable `.eh_frame_hdr`.

Risks:
- Parser is intentionally conservative: unsupported 64-bit `.eh_frame` lengths, unknown augmentation/encoding cases, malformed relocation layouts, or partial records cause fallback/unoptimized handling.
- If any `.eh_frame` input is unrecognized, header table generation is degraded by omitting the sorted lookup table.
- Post-map PLT FDE handling is delicate because mappings may already be frozen.
- Runtime correctness depends on relocations having been applied before header FDE sorting/PC extraction.

Study notes:
- Start with `Eh_frame::add_ehframe_input_section`, then `read_cie`/`read_fde`, then `set_final_data_size` and `do_write`.
- The merge key for CIEs is only `personality_name_ + contents_`; that is the core dedup rule.
