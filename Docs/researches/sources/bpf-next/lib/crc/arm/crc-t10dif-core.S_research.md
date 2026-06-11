# Research: sources/bpf-next/lib/crc/arm/crc-t10dif-core.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm/crc-t10dif-core.S`
- Purpose: ARMv7/ARMv8 AArch32 NEON/PMULL implementation of CRC-T10DIF, with two entry points: full PMULL reduction to a `u16` and a p8-based fold path that emits a 16-byte intermediate.
- Key symbols: macros `pmull16x64_p8`, `pmull16x64_p64`, `fold_32_bytes`, `fold_16_bytes`, `crct10dif`; functions `crc_t10dif_pmull64`, `crc_t10dif_pmull8`; rodata fold constants and byte-shift tables. The code depends on `armv8-a` crypto/neon support and assumes `len >= 16`.
- Risks/study notes: correctness is sensitive to endian handling (`CPU_LE`, `vrev64`, `vswp`) and to the partial-tail path that re-partitions the final `16 + len` bytes. The p8 path does not directly return a CRC; callers must post-process the 16-byte folded buffer.
