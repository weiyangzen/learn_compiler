# Research: sources/bpf-next/lib/crc/crc16.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc16.c`
- Purpose: generic reflected CRC-16 implementation using a static table for polynomial `0x8005`.
- Key symbols: `crc16_table[256]`, `crc16()`, module metadata.
- Risks/study notes: update logic is little-endian/reflected (`crc >> 8`), unlike the T10DIF and ITU-T variants. The table is private, so only the function is exported.
