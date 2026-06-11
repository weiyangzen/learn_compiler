# Research: sources/bpf-next/lib/crypto/poly1305-donna32.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/poly1305-donna32.c`
Purpose: 32-bit limb implementation of Poly1305 core math. Important symbols: `poly1305_core_setkey()` clamps `r` and precomputes `5*r`; `poly1305_core_blocks()` ingests blocks with 26-bit limbs and partial reduction; `poly1305_core_emit()` fully carries, conditionally subtracts `p`, adds the nonce, and serializes the tag. Dependencies/integration: wired through `<crypto/internal/poly1305.h>` and exported for higher-level Poly1305 code. Risks/study notes: the 26-bit radix and masking constants are the main representation choice; follow `hibit` handling to understand full-block vs final-block semantics.
