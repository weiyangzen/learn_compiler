# Research: sources/bpf-next/lib/crc/crc-itu-t.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc-itu-t.c`
- Purpose: generic CRC-ITU-T V.41 implementation with a precomputed 256-entry table.
- Key symbols: `crc_itu_t_table[256]`, `crc_itu_t()`, module metadata. It relies on `crc_itu_t_byte()` from the public header.
- Risks/study notes: this is a big-endian/natural-bit-order CRC16 flavor distinct from CRC-CCITT and CRC-T10DIF despite similar width. Callers pass in the running CRC directly; no init/final XOR logic exists here.
