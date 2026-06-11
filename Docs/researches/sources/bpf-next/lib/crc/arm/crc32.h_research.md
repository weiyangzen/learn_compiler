# Research: sources/bpf-next/lib/crc/arm/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm/crc32.h`
- Purpose: ARM runtime dispatch for CRC32 and CRC32C, choosing between generic code, ARM CRC instructions, and PMULL acceleration.
- Key symbols: static keys `have_crc32`, `have_pmull`; `PMULL_MIN_LEN`; `crc32_le_scalar()`, `crc32_le_arch()`, `crc32c_scalar()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`. Depends on `HWCAP2_CRC32`, `HWCAP2_PMULL`, `may_use_simd()`, `round_down()`.
- Risks/study notes: PMULL path manually aligns `p` to 16 bytes by consuming a scalar prefix, then a scalar suffix handles leftovers. Big-endian CRC32 is explicitly not accelerated here.
