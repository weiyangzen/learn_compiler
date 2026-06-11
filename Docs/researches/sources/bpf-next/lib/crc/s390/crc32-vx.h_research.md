# Research: sources/bpf-next/lib/crc/s390/crc32-vx.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/s390/crc32-vx.h`
- Purpose: small interface header declaring the s390 vector-accelerated CRC32 workers.
- Key symbols: `crc32_be_vgfm_16()`, `crc32_le_vgfm_16()`, `crc32c_le_vgfm_16()`.
- Risks/study notes: these helpers are low-level and assume callers already enforced minimum length and alignment strategy.
