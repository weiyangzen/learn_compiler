# Research: sources/bpf-next/lib/crc/arm/crc32-core.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm/crc32-core.S`
- Purpose: ARM AArch32 accelerated CRC32/CRC32C assembly, combining ARMv8 CRC instructions for scalar updates and PMULL-based folding for large aligned little-endian buffers.
- Key symbols: constants blocks `.Lcrc32_constants` and `.Lcrc32c_constants`; `crc32_pmull_le`, `crc32c_pmull_le`, `crc32_armv8_le`, `crc32c_armv8_le`; macro `__crc32`. Dependencies include `.arch_extension crc`, NEON/crypto, and endian fixups through `ARM_BE8`.
- Risks/study notes: PMULL path assumes buffer lengths are rounded down to 16-byte multiples and large enough for folding logic; wrappers must align and split the buffer correctly. Scalar path has distinct aligned/unaligned and tail handlers, which are common places for off-by-one mistakes.
