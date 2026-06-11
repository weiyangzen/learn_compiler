# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-core.S`
- Purpose: Minimal single-block SM4 Crypto Extension backend used by the standalone `sm4-ce` cipher driver. It encrypts/decrypts one block with a provided round-key schedule.
- Important symbols: `sm4_ce_do_crypt`, local `sm4e` macro, and fixed use of `v0`-`v8`. Dependencies are only `asm/assembler.h` and the caller-provided key schedule layout. Risks/study notes: endianness conversion is baked into the routine (`rev32`, `rev64`, `ext`); no batching or mode logic exists here.
