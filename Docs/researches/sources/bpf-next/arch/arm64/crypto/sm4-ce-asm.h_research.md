# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-asm.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-asm.h`
- Purpose: Shared macro library for SM4 Crypto Extension assembly files. It abstracts round-key loading and 1/2/4/8-block encrypt primitives in both native and big-endian transformed forms.
- Important symbols: `SM4_PREPARE`, `SM4_CRYPT_BLK*`, `SM4_CRYPT_BLK*_BE`. Dependencies are implicit on `sm4e` instruction definitions in includers and on `v24`-`v31` holding the 32 round keys. Risks/study notes: macros clobber a fixed register set and embed endian shuffles (`rev32`, `rev64`, `ext`); callers must match that contract exactly.
