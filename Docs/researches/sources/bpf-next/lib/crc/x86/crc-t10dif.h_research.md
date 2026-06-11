# Research: sources/bpf-next/lib/crc/x86/crc-t10dif.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/x86/crc-t10dif.h`
- Purpose: x86 runtime dispatch for CRC-T10DIF using PCLMUL/VPCLMUL implementations.
- Key symbols: static key `have_pclmulqdq`; `DECLARE_CRC_PCLMUL_FUNCS(crc16_msb, u16)`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`.
- Risks/study notes: init upgrades the static call to AVX2 or AVX-512 variants when available, but only after confirming `PCLMULQDQ`. Fallback is always `crc_t10dif_generic()`.
