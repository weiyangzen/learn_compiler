# Research: sources/bpf-next/lib/crypto/powerpc/aes-tab-4k.S

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes-tab-4k.S`
Purpose: data-only AES lookup tables for the PPC SPE implementation. Important symbols: `PPC_AES_4K_ENCTAB`, `PPC_AES_4K_DECTAB`, and `PPC_AES_4K_DECTAB2`; the `R()` macro materializes rotated table words. Dependencies/integration: consumed by SPE encryption/decryption cores and key expansion macros. Risks/study notes: the file itself warns about cache-timing exposure from table lookups; alignment and rotated layout are optimized for SPE addressing constraints rather than generic readability.
