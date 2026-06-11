# Research: sources/bpf-next/lib/crc/x86/crc64.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crc/x86/crc64.h`
Defines x86 arch dispatch for CRC64 using PCLMUL/VPCLMUL, with `have_pclmulqdq` as a static key and `DECLARE_CRC_PCLMUL_FUNCS` declarations for MSB/LSB variants. `crc64_be_arch()` and `crc64_nvme_arch()` optimistically invoke `CRC_PCLMUL(...)` against specific constant tables, then fall back to `crc64_*_generic` if the fast path is unavailable. `crc64_mod_init_arch()` enables the static branch when `X86_FEATURE_PCLMULQDQ` is present and upgrades static calls to AVX2/AVX512 VPCLMUL implementations when available. Study note: this file is mostly runtime feature plumbing; the important integration surface is static keys plus static-call retargeting, and risk lies in CPU feature detection or constant-table pairing mistakes.
