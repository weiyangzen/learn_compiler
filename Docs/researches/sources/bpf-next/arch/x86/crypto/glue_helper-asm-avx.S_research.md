# Research: sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx.S`
Purpose: tiny assembly macro library for 128-bit block ciphers implemented with AVX/XMM registers.

Important symbols/configuration: `load_8way` and `store_8way` move eight 16-byte blocks; `store_cbc_8way` performs CBC decrypt post-XOR against previous ciphertext/IV before storing.

Dependencies/integration: included by CAST6, Serpent AVX, and Twofish AVX assembly. Assumes 128-bit block size and contiguous block layout.

Risks/study notes: `store_cbc_8way` encodes the CBC chaining order explicitly; if block ordering inside a cipher core changes, this helper must still match output register ordering.
