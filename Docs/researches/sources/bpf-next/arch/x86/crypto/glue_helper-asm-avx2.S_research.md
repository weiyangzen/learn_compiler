# Research: sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx2.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx2.S`
Purpose: AVX2 variant of the shared glue macros for 128-bit block ciphers operating on 16 blocks at a time in YMM registers.

Important symbols/configuration: `load_16way`, `store_16way`, and `store_cbc_16way`. CBC helper constructs the first XOR input by inserting the IV into the upper 128 bits of a temp register, then XORs subsequent lanes against shifted ciphertext positions.

Dependencies/integration: used by AVX2 Serpent and similar 16-way block implementations. Assumes each YMM register holds two 128-bit blocks.

Risks/study notes: the lane/offset math in `store_cbc_16way` is easy to misread; verify ciphertext alignment carefully when auditing CBC output order.
