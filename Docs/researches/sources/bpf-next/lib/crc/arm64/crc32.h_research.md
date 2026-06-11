# Research: sources/bpf-next/lib/crc/arm64/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc32.h`
- Purpose: arm64 inline dispatch layer for CRC32/CRC32C/CRC32-BE, selecting generic, scalar CRC instructions, or 4-way PMULL code.
- Key symbols: `min_len = 1024`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch()`, `crc32_optimizations_arch()`. It depends on `alternative_has_cap_likely(ARM64_HAS_CRC32)`, `cpu_have_named_feature(PMULL)`, `may_use_simd()`.
- Risks/study notes: the PMULL path is deliberately high-threshold and only processes `round_down(len, 64)` bytes, leaving the tail for scalar CRC instructions. Optimization reporting includes BE support on this arch, unlike several others.
