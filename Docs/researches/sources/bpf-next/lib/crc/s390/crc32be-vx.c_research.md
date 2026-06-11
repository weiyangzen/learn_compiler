# Research: sources/bpf-next/lib/crc/s390/crc32be-vx.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/s390/crc32be-vx.c`
- Purpose: s390 VX implementation of big-endian CRC32 using vector Galois-field multiply instructions.
- Key symbols: constant register assignments, `constants_CRC_32_BE[]`, and worker `crc32_be_vgfm_16()`.
- Risks/study notes: the algorithm processes 64-byte chunks in four parallel vector registers, then folds to 128, 96, 64, and finally applies Barrett reduction. The constants encode specific polynomial-domain assumptions; BE and LE files are not interchangeable.
