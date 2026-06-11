# Research: sources/bpf-next/lib/crc/arm64/crc32-core.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc32-core.S`
- Purpose: arm64 assembly implementations for CRC32/CRC32C in LE and BE modes plus 4-way interleaved PMULL-assisted reducers for large buffers.
- Key symbols: macro `__crc32` generates `crc32_le_arm64`, `crc32c_le_arm64`, `crc32_be_arm64`; macro `crc4way` generates `crc32c_le_arm64_4way`, `crc32_le_arm64_4way`, `crc32_be_arm64_4way`. Large rodata tables `.L0` and `.L1` hold fold coefficients.
- Risks/study notes: the 4-way path only works on lengths rounded in 64-byte blocks and depends on PMULL for stream combination, while the simple path handles all sizes. Endian conversion uses separate macros for bit and byte transforms, so BE correctness is instruction-order sensitive.
