# Research: sources/binutils-gdb/gas/listing.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/listing.c`
Purpose: implements assembly listing generation: per-line source/data association, pagination, diagnostics embedding, source rereading, and symbol table dumps.

Important symbols/configuration: active only when `NO_LISTING` is not defined. Core structures are `file_info_struct`, `list_info_struct`, `list_message`; state includes listing dimensions (`listing_lhs_width`, `paper_width`, `paper_height`), file caches, and page/title/subtitle tracking. Key APIs: `listing_newline`, `listing_override_tail`, `listing_prev_line`, `listing_print`, `listing_file`, `listing_eject`, `listing_list`, `listing_psize`, `listing_title`, `listing_source_line`, `listing_source_file`.

Dependencies/integration: depends on `as.h`, `filenames.h`, `safe-ctype.h`, `input-file.h`, `subsegs.h`, `bfdver.h`, frag/listing linkage (`frag_now`, `frag_new`, `frag_wane`, `frag->line`), source-location helpers, and symbol-table traversal.

Risks: listing works by attaching frags to source lines, so late/section-crossing emissions are approximated and require hacks like `listing_override_tail`. Complex interaction with debug sections, stdin buffering, HLL source interleaving, and continuation lines makes misassociation possible.

Study notes: the file mixes collection and rendering. During parsing, `listing_newline` inserts tiny frags to mark source boundaries; after assembly, rendering walks those markers, rereads source files, and reconstructs emitted bytes from frag chains.
