# Research: sources/bpf-next/lib/crc/crc7.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc7.c`
- Purpose: generic CRC7 update routine for an MSB-first, left-aligned-in-byte CRC7 representation.
- Key symbols: `crc7_be_syndrome_table[256]`, `crc7_be()`, module metadata.
- Risks/study notes: callers must remember the returned CRC is left-aligned in the byte, with bit 0 unused. The table embodies the polynomial `x^7 + x^3 + 1`.
