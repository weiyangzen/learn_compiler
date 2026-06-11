# Research: sources/bpf-next/arch/arm64/crypto/aes-glue-neon.c

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-glue-neon.c`
Purpose: thin build-time wrapper for the NEON AES variant. It includes `aes-glue.c` without defining `USE_V8_CRYPTO_EXTENSIONS`.

Important symbols/configuration: absence of the define selects `MODE="neon"`, lower priority, and NEON-named implementation symbols inside the shared source. Integration is symmetric with the CE wrapper.

Risks/study notes: same inclusion-based maintenance tradeoffs as the CE wrapper. Any generic change must remain valid for both instruction-set backends.
