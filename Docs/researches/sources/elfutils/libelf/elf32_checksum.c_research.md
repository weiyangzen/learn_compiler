# Research: sources/elfutils/libelf/elf32_checksum.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_checksum.c`
Purpose: computes a checksum over the “permanent” parts of an ELF file by iterating non-strippable sections and CRC32-ing their external-format bytes.

Important symbols/configuration:
- `elfw2(LIBELFBITS,checksum)` is the exported 32/64-bit-templated implementation.
- `process_block(crc, data)` wraps `__libelf_crc32`.
- Uses `SECTION_STRIP_P` from `elf-knowledge.h` to exclude removable sections.
- Determines `same_byte_order` from `e_ident[EI_DATA]` vs host `BYTE_ORDER`.
- Falls back from `elf_rawdata` to `elf_getdata`; when host/file endianness differ, it temporarily converts via `elfw2(...,xlatetof)` and restores with `elfw2(...,xlatetom)`.

Dependencies:
- `gelf.h`, `libelfP.h`, `elf-knowledge.h`.
- Internal APIs: `elf_getshdrstrndx`, `elf_nextscn`, `gelf_getshdr`, `elf_strptr`, `elf_rawdata`, `elf_getdata`, translation helpers, lock helpers, error setters.

Integration role:
- Internal checksum facility for libelf callers needing stable content checks over semantically retained sections.
- Relies on libelf’s raw-data and converted-data abstractions rather than direct file parsing.

Risks:
- The function mutates data buffers temporarily during endian conversion; it mitigates this by taking a write lock when byte order differs.
- Checksum semantics depend on `SECTION_STRIP_P`, so policy changes alter output compatibility.
- User-added data reachable only via `elf_getdata` is included; raw file bytes and reconstructed bytes may differ for synthesized sections.

Study notes:
- “Repeatable results” here means hashing external/file representation, not in-memory native layout.
- `SHT_NOBITS` is skipped because it has no file payload.
