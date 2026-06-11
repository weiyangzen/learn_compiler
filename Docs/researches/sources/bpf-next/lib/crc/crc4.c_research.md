# Research: sources/bpf-next/lib/crc/crc4.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc4.c`
- Purpose: tiny nibble-table CRC4 implementation over a caller-specified bit count.
- Key symbols: `crc4_tab[]`, `crc4()`, module metadata.
- Risks/study notes: `x &= (1ull << bits) - 1` is only safe for `bits < 64`; the file does not guard against `bits == 64`. The function left-aligns the logical bitstream into 4-bit chunks by rounding `bits` up to a nibble boundary.
