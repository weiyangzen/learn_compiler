# Research: sources/bpf-next/lib/crc/arm/crc-t10dif.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm/crc-t10dif.h`
- Purpose: ARM glue that selects between generic CRC-T10DIF and the ARM NEON/PMULL backends at runtime.
- Key symbols: static keys `have_neon`, `have_pmull`; threshold `CRC_T10DIF_PMULL_CHUNK_SIZE`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`. It depends on `may_use_simd()`, `scoped_ksimd()`, `elf_hwcap`, and `elf_hwcap2`.
- Risks/study notes: PMULL is used only for `length >= 16`; the NEON-only fallback needs `length > 16` because it emits a 16-byte folded block then runs `crc_t10dif_generic()` on it. Runtime capability detection is static-key based, so init ordering matters.
