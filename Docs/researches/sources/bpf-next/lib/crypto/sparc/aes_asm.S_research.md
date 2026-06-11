# Research: sources/bpf-next/lib/crypto/sparc/aes_asm.S

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/aes_asm.S`
- Purpose: SPARC64 assembly backend for AES key expansion and ECB/CBC/CTR encrypt/decrypt for 128/192/256-bit keys.
- Important symbols: many round macros (`ENCRYPT_*`, `DECRYPT_*`), key expansion entry `aes_sparc64_key_expand`, per-key-size block functions, key preloading helpers, and mode helpers like `aes_sparc64_ecb_encrypt_128`.
- Dependencies/integration: relies on SPARC VIS/AES opcode macros from `<asm/opcodes.h>` and `<asm/visasm.h>`; C wrappers in `aes.h` export and dispatch to these routines.
- Risks: highly ABI- and register-layout-sensitive; mode routines assume block-aligned lengths and exact IV/key pointer conventions; CTR carry propagation is hand-coded and easy to audit incorrectly.
- Study notes: assembly is organized in layers: reusable round macros, key expansion, single-block primitives, key-load helpers, then multi-block mode helpers.
