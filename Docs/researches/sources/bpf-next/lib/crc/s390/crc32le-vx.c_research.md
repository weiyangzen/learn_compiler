# Research: sources/bpf-next/lib/crc/s390/crc32le-vx.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/s390/crc32le-vx.c`
- Purpose: s390 VX implementation shared by reflected CRC32 and CRC32C, parameterized by a constants table.
- Key symbols: `constants_CRC_32_LE[]`, `constants_CRC_32C_LE[]`, helper `crc32_le_vgfm_generic()`, wrappers `crc32_le_vgfm_16()` and `crc32c_le_vgfm_16()`.
- Risks/study notes: input bytes are permuted from BE load order into LE/reflected processing order before folding. The shared generic worker reduces duplication but makes constant-table correctness even more central.
