# Research: sources/bpf-next/arch/x86/crypto/serpent-avx-x86_64-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-avx-x86_64-asm_64.S`
Purpose: 8-way AVX/XMM Serpent implementation for ECB and CBC decrypt on x86_64.

Important symbols/configuration: internal cores are `__serpent_enc_blk8_avx` and `__serpent_dec_blk8_avx`; exported wrappers are `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`. The file encodes all Serpent S-boxes and inverse S-boxes as macros (`S0..S7`, `SI0..SI7`), key mixing (`K2`), and linear/inverse linear transforms (`LK2`, `KL2`), with 32 full rounds plus final whitening.

Dependencies/integration: includes [glue_helper-asm-avx.S] for block load/store/CBC post-XOR. Reads round keys directly from the `serpent_ctx` layout via `get_key`.

Risks/study notes: the decryption core outputs registers in a different logical order (`RC/RD/RB/RE`) and wrappers compensate during store; that ordering is an easy review trap. No `vzeroupper` is used because this file stays in XMM space.
