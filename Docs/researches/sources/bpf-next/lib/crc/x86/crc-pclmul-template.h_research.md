# Research: sources/bpf-next/lib/crc/x86/crc-pclmul-template.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/x86/crc-pclmul-template.h`
- Purpose: x86 C-side declarations and dispatch helpers for the template-generated PCLMUL CRC functions.
- Key symbols: `DECLARE_CRC_PCLMUL_FUNCS`, static call definition, feature probes `have_vpclmul()` and `have_avx512()`, and dispatch macro `CRC_PCLMUL(...)`.
- Risks/study notes: the macro centralizes the policy that accelerated PCLMUL paths require at least 16 bytes and `irq_fpu_usable()`. Static-call indirection means init code can switch between SSE, AVX2, and AVX-512 implementations without changing call sites.
