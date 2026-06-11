# Research: sources/bpf-next/lib/crypto/s390/chacha-s390.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/chacha-s390.h`
- Purpose: minimal arch header declaring `chacha20_vx()`.
- Important symbols: single prototype `void chacha20_vx(u8 *out, const u8 *inp, size_t len, const u32 *key, const u32 *counter);`.
- Dependencies/integration: consumed by `lib/crypto/s390/chacha.h`; relies on kernel integer types from the including translation unit.
- Risks: no feature guards or ABI comments here, so correctness depends on callers respecting the assembly contract.
- Study notes: this file is just the C/asm boundary.
