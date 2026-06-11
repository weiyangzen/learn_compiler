# Research: sources/bpf-next/lib/crypto/poly1305-donna64.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/poly1305-donna64.c`
Purpose: 64-bit limb implementation of Poly1305 core math. Important symbols: same public trio as the 32-bit version, but it uses a 44/44/42-bit limb layout and `u128` intermediates. Dependencies/integration: same interface as the 32-bit backend, enabling higher-level code to choose per-arch implementation transparently. Risks/study notes: the logic mirrors the 32-bit file but the representation is different; compare the carry schedule and `s = 20*r` precompute against the 32-bit `s = 5*r`.
