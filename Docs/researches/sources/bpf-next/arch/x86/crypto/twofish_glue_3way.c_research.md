# Research: sources/bpf-next/arch/x86/crypto/twofish_glue_3way.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish_glue_3way.c`
Purpose: registers 3-way parallel Twofish ECB/CBC skcipher implementations and exports the 3-way helpers.

Important symbols/configuration: exports `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, and `twofish_dec_blk_cbc_3way`; priority 300. `twofish_dec_blk_cbc_3way()` handles in-place CBC decrypt by buffering two ciphertext blocks, decrypting three blocks, and XORing blocks 2-3 with previous ciphertext. `is_blacklisted_cpu()` disables the module on Intel Bonnell/Saltwell Atom and Pentium 4 unless `force` is set.

Dependencies/integration: depends on [twofish.h] and [ecb_cbc_helpers.h]. AVX Twofish glue reuses `twofish_dec_blk_cbc_3way` for leftovers.

Risks/study notes: the CPU blacklist is performance-motivated, not correctness-motivated, and is unusual among these crypto modules. `ECB_WALK_START(..., -1)` means no FPU gating here because the code is plain GPR assembly.
