# Research: sources/bpf-next/crypto/seed.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/seed.c`
Purpose: generic implementation of the SEED block cipher. Important symbols: large SS-box tables, round constants `KC[]`, `seed_set_key()` generating 32 round words, and `seed_encrypt()/seed_decrypt()` implementing 16 Feistel rounds via macro `OP`. Dependencies: `crypto/algapi.h`, unaligned big-endian loads/stores, and raw cipher registration. Integration role: registers `"seed"` / `"seed-generic"` as a fixed-size block cipher. Risks/study notes: macro-heavy round logic is compact but harder to audit; key length is fixed at 16 bytes by algorithm registration.
