# Research: sources/binutils-gdb/bfd/srec.c

Source group: `group-000149-15d60a3f4ca4`
Grouped report: `Docs/researches/groups/group-000149-15d60a3f4ca4_research.md`

## `sources/binutils-gdb/bfd/srec.c`
Purpose: BFD backend for Motorola S-record input/output, including an extended “symbolsrec” variant that embeds a simple symbol table in the text stream.

Important symbols/configuration:
- Global output knobs: `_bfd_srec_len` controls payload bytes per record; `_bfd_srec_forceS3` forces 32-bit-address `S3` output.
- In-memory output buffering: `srec_data_list_struct` stores pending address/data chunks sorted by address.
- Symbol support: `struct srec_symbol` plus `srec_new_symbol`, `srec_canonicalize_symtab`, `srec_write_symbols`.
- Input pipeline: `srec_object_p` / `symbolsrec_object_p` -> `srec_scan` -> lazily materialized section contents via `srec_read_section` / `srec_get_section_contents`.
- Output pipeline: `srec_set_section_contents` accumulates chunks; `srec_write_record`, `srec_write_section`, `srec_write_terminator` serialize them.

Dependencies and integration:
- Uses generic BFD sections/symbols but no relocation support.
- Depends on hex helpers from `safe-ctype.h` and `libiberty` (`hex_init`, `hex_value`, `hex_p`).
- Publishes two `bfd_target`s: `srec_vec` and `symbolsrec_vec`.

Integration role:
- Imports sparse ASCII address/data streams as one or more contiguous BFD sections.
- Exports allocated/loadable sections back into ordered S-record streams for tools like `objcopy`.
- Optional symbol-mode makes BFD interoperate with ICE/debugger-style nonstandard S-record symbol blocks.

Risks:
- Parsing is single-pass and strict; malformed line structure, checksum mismatch, or unexpected characters hard-fail the load.
- Section grouping depends on contiguous addresses encountered during scan; out-of-order but overlapping data becomes multiple sections rather than merged content.
- `_bfd_srec_len` is mutable global state, so callers changing it affect all later S-record output in-process.

Study notes:
- `srec_scan` is the key reader: it both validates records and decides section boundaries.
- Writer logic is intentionally simple: collect chunks first, then emit header, sorted records, and terminator.
