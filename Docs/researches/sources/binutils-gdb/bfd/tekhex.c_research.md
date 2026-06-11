# Research: sources/binutils-gdb/bfd/tekhex.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/tekhex.c`
- Purpose: full BFD backend for Extended Tektronix Hex files, supporting data and symbol records but not relocations.
- Important symbols: `tekhex_init` builds the checksum lookup table; `find_chunk`/`insert_byte`/`move_section_contents` implement sparse paged storage; `first_phase` parses records and synthesizes sections/symbols; `pass_over` scans the text format; `tekhex_object_p`, `tekhex_get_section_contents`, `tekhex_set_section_contents`, `tekhex_write_object_contents`; `tekhex_vec` publishes the target.
- Dependencies: uses generic BFD section/symbol machinery, libiberty hex helpers, and many generic jump-table implementations. Data is stored in `abfd->tdata.tekhex_data` with chunked sparse memory and a linked symbol list.
- Integration role: enables objdump/objcopy/BFD clients to read TekHex inputs into synthetic sections and symbols, and to emit TekHex by collecting section contents and output symbols until final write.
- Risks: parser is permissive but format-specific; section synthesis can create alternate code/data sections with identical names; section sizes are rejected if the high bit is set, guarding fuzz cases but also embedding a 32-bit-ish limit; sparse storage ignores zero bytes on insert, so semantic dependence on explicit zero initialization would be invisible.
- Study notes: the backend is read-pass first, then lazy section-content access from sparse chunks. Output is “collect then splurge,” not streaming. Symbol subtype handling (`'2'/'6'` absolute, `'3'/'7'` code, `'4'/'8'` data) is central to understanding emitted symbol classes.
