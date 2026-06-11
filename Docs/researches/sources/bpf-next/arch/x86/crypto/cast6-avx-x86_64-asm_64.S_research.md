# Research: sources/bpf-next/arch/x86/crypto/cast6-avx-x86_64-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/cast6-avx-x86_64-asm_64.S`
Purpose: implements 8-way parallel CAST6 encrypt/decrypt/CBC-decrypt on x86_64 with AVX/XMM registers.

Important symbols/configuration: exported entry points are `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, and `cast6_cbc_dec_8way`; internal cores are `__cast6_enc_blk8` and `__cast6_dec_blk8`. The file builds CAST6 round structure with dense macros: `F1_2/F2_2/F3_2`, `Q/QBAR`, `get_round_keys`, `preload_rkr`, and byte-transpose helpers. Context layout assumptions are hard-coded with `km=0` and `kr=(12*4*4)` plus external S-box symbols `cast_s1..cast_s4`.

Dependencies/integration: includes [glue_helper-asm-avx.S] for `load_8way`, `store_8way`, and `store_cbc_8way`. It expects a `struct cast6_ctx` memory layout matching the offsets used for masking/broadcasting round material.

Risks/study notes: this is ABI-sensitive assembly; any `struct cast6_ctx` layout change would silently break it. CBC decrypt post-processing is split between decrypting blocks here and XOR chaining via `store_cbc_8way`, so read both together when validating mode correctness.
