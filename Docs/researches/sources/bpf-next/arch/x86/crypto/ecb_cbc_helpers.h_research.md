# Research: sources/bpf-next/arch/x86/crypto/ecb_cbc_helpers.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/ecb_cbc_helpers.h`
Purpose: shared macro layer that builds high-throughput ECB/CBC skcipher loops without indirect calls, while handling skcipher walking and kernel FPU lifetimes.

Important symbols/configuration: `ECB_WALK_START/END`, `CBC_WALK_START/END`, `ECB_BLOCK`, `CBC_ENC_BLOCK`, and `CBC_DEC_BLOCK`. `do_fpu` is enabled only when request size reaches `fpu_blocks * blocksize`; `kernel_fpu_begin/end()` wrap only the vectorizable portion.

Dependencies/integration: relies on `skcipher_walk_virt()`/`skcipher_walk_done()` and on block helpers passed in by glue files. CBC helpers use `crypto_xor_cpy`, `crypto_xor`, `memcpy`, and a one-block stack buffer for in-place decrypt edge cases.

Risks/study notes: these macros are correctness-critical because they own IV updates, in-place behavior, and FPU transitions. `CBC_DEC_BLOCK` updates `walk.iv` from the last ciphertext block, so vector assembly only needs raw block decryption plus intra-batch XOR where applicable.
