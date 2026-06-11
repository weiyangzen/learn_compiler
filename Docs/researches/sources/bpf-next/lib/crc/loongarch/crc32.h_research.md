# Research: sources/bpf-next/lib/crc/loongarch/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/loongarch/crc32.h`
- Purpose: LoongArch inline CRC32/CRC32C backends using LoongArch `crc*` instructions when available.
- Key symbols: asm macros `_CRC32`, `CRC32`, `CRC32C`; static key `have_crc32`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`. It depends on unaligned little-endian loads.
- Risks/study notes: only LE and CRC32C are accelerated; BE remains generic. The implementation processes 64/32/16/8-bit chunks opportunistically, so unaligned load helpers are part of correctness.
