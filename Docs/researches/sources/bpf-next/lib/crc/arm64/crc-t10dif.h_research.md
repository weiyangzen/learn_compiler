# Research: sources/bpf-next/lib/crc/arm64/crc-t10dif.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc-t10dif.h`
- Purpose: arm64 runtime selector for CRC-T10DIF using ASIMD and PMULL features.
- Key symbols: static keys `have_asimd`, `have_pmull`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()` using `cpu_have_named_feature(ASIMD/PMULL)`. It depends on `may_use_simd()` and `scoped_ksimd()`.
- Risks/study notes: like the ARM version, the ASIMD-without-PMULL path only applies for `length > 16` because it requires a final generic reduction over a 16-byte intermediate. Feature checks are CPU-feature based rather than HWCAP-based.
