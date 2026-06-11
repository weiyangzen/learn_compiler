# Research: sources/bpf-next/arch/x86/crypto/serpent-sse2-i586-asm_32.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-sse2-i586-asm_32.S`
Purpose: 32-bit i586/SSE2 Serpent implementation processing 4 blocks in parallel.

Important symbols/configuration: exports `__serpent_enc_blk_4way` and `serpent_dec_blk_4way`. Macros implement Serpent round logic, transposition, optional XOR-on-store for encryption (`arg_xor`), and 4-way block packing/unpacking.

Dependencies/integration: paired with [serpent-sse2.h] and [serpent_sse2_glue.c] under `CONFIG_X86_32`. Uses regparm-like stack argument offsets and assumes SSE2/XMM availability.

Risks/study notes: encryption supports an in-place XOR-store mode used by higher-level helpers; decryption does not, so CBC post-processing is handled in C. This file is dense but structurally similar to the x86_64 SSE2 variant.
