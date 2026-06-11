# Research: sources/bpf-next/lib/crc/arm64/crc-t10dif-core.S

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/arm64/crc-t10dif-core.S`
- Purpose: arm64 ASIMD/PMULL CRC-T10DIF implementation, structurally similar to the ARM version but using AArch64 vector instructions and two entry points (`p8` and `p64`).
- Key symbols: local helper `__pmull_p8_16x64`, macro family `pmull16x64_*`, `crc_t10dif_pmull_p8`, `crc_t10dif_pmull_p64`, and rodata fold/Barrett constants. It assumes `len >= 16`.
- Risks/study notes: the algorithm relies on repeated folding from 128-byte windows down to 16 bytes, then Barrett reduction; the partial-segment path is subtle and table-driven. `crc_t10dif_pmull_p8` produces a folded 16-byte buffer, not the final `u16`.
