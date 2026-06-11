# Research: sources/bpf-next/arch/arm64/crypto/aes-glue-ce.c

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-glue-ce.c`
Purpose: thin build-time variant wrapper that enables the generic AES glue code for ARMv8 Crypto Extensions. It sets `USE_V8_CRYPTO_EXTENSIONS` then includes `aes-glue.c`.

Important symbols/configuration: the only symbol effect is the preprocessor define, which changes names, priority, feature gating, and implementation function bindings inside `aes-glue.c`. Integration role is code reuse without duplicating the generic skcipher plumbing.

Risks/study notes: this inclusion-based pattern means changes to `aes-glue.c` affect both CE and NEON variants; variant-specific assumptions must remain fully preprocessor-guarded.
