# Research: sources/bpf-next/lib/crc/arm64/crc64-neon-inner.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc64-neon-inner.c`
- Purpose: arm64 C-intrinsics backend for NVMe CRC64 using PMULL-capable NEON operations over 16-byte chunks.
- Key symbols: constant arrays `fold_consts_val`, `bconsts_val`; helper intrinsics wrappers `pmull64()`, `pmull64_high()`, `pmull64_hi_lo()`; exported worker `crc64_nvme_arm64_c()`.
- Risks/study notes: the loop assumes chunks of 16 bytes and stops when `< 16` remain; callers must split tails correctly. Final reduction uses a specific Barrett formulation for the NVMe reflected polynomial, so constant integrity is essential.
