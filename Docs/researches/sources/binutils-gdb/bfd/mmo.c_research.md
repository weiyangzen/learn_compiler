# Research: sources/binutils-gdb/bfd/mmo.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/mmo.c`
Purpose: BFD backend for MMIX `mmo` objects, handling both identification/parsing of existing MMO files and emission of new ones. It maps MMO’s lopcode stream format onto BFD sections, symbols, start address, and target metadata.

Important symbols/configuration:
- Lopcode constants: `LOP_*`, `LOP_QUOTE_NEXT`, `SPEC_DATA_SECTION`, `LOP_SPEC_SECTION`.
- Size/sanity guards: `MMO_SEC_CONTENTS_CHUNK_SIZE`, `MAX_SECTION_NAME_SIZE`, `MAX_ARTIFICIAL_SECTION_SIZE`.
- Core state: `struct mmo_data_struct` (`tdata_type`) stores symbol-building state, creation time, buffered byte IO state, and consistency flags.
- Section backing store: `struct mmo_data_list_struct` plus `mmo_section_data(sec)` implements sparse, chunked section contents.
- Symbol encoding/decoding: `mmo_get_symbols`, `mmo_internal_add_3_sym`, `mmo_internal_3_length`, `mmo_internal_3_dump`, `mmo_beb128_out`.
- Target registration: `const bfd_target mmix_mmo_vec`.

Dependencies:
- BFD core APIs from `bfd.h`, `libbfd.h`, `libiberty.h`.
- MMIX-specific constants from `elf/mmix.h` and `opcode/mmix.h`.
- Uses generic BFD helpers heavily via jump-table macros for unsupported features.

Integration role:
- `mmo_object_p` validates the wire format, allocates backend state with `mmo_mkobject`, scans the whole file via `mmo_scan`, and sets arch/mach to `bfd_arch_mmix`.
- `mmo_scan` is the central parser: it interprets all supported lopcodes, creates/extends sections, applies XOR-style fixups, parses special section metadata, extracts start-register state, and decodes symbols.
- `mmo_write_object_contents` emits the full file: header, sections, register contents (`LOP_POST`), then trie-compressed symbols and `LOP_END`.
- Special data type 80 is used as an internal section-description envelope so non-native BFD sections can round-trip through MMO.

Risks:
- Format handling is strict and stateful; subtle malformed input can fail late after partial parsing.
- `mmo_get_loc` manages sparse chunks manually; overlapping or fragmented requests can return `NULL`, so callers must be chunk-aware.
- Symbol consistency around `:Main` and start address is enforced unless content-free objects suppress checks.
- Serialization size limits are real: MMO symbol table is capped at `65535` words, and oversized tables degrade to a `Main`-only export.
- Several comments mark unimplemented or weakly tested areas: line numbers, some debug behavior, and special-case diagnostics.

Study notes:
- This backend is effectively a bidirectional translation layer between a stream-based object format and BFD’s section-centric model.
- The trie-based symbol encoding is the most format-specific logic; read `mmo_get_symbols` and `mmo_internal_3_dump` together.
- The code treats `.text`/`.data` specially based on high VMA bits and synthesizes `.MMIX.sec.N` or `.MMIX.spec_data.N` when needed.
