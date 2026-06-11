# Research: sources/bpf-next/fs/udf/unicode.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/unicode.c`
- **Purpose:** Convert between OSTA Compressed Unicode (CS0) and Linux-visible filenames / strings, including mangling for invalid or unrepresentable names.
- **Key symbols:** `get_utf16_char()` decodes 8-bit/16-bit CS0 and surrogate pairs; `udf_name_from_CS0()` converts to output charset or UTF-8 and optionally appends `#CRC` when translation is lossy or truncated; `udf_name_to_CS0()` encodes UTF-8/NLS input back to CS0; `udf_dstrCS0toChar()`, `udf_get_filename()`, `udf_put_filename()` are the public entry points.
- **Dependencies / integration:** Uses the superblock NLS mapping and CRC-ITU-T. Directory code (`namei.c`, `symlink.c`, mount-time volume ID parsing) depends on it for visible names.
- **Risks / study notes:** Slash translation and CRC-based mangling are Linux-facing policy, not just decoding. Invalid or oversized names are normalized rather than always rejected, so round-trip fidelity is not guaranteed.
