# Research: sources/bpf-next/lib/crypto/powerpc/aes-spe-modes.S

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes-spe-modes.S`
Purpose: PowerPC SPE mode wrappers for ECB, CBC, CTR, and XTS over the single-block AES cores. Important symbols: `_GLOBAL(ppc_encrypt_aes)`, `ppc_decrypt_aes`, `ppc_encrypt_ecb/decrypt_ecb`, `ppc_encrypt_cbc/decrypt_cbc`, `ppc_crypt_ctr`, and `ppc_encrypt_xts/decrypt_xts`; many macros abstract endian-specific loads/stores and tweak math (`GF128_MUL`). Dependencies/integration: depends on `aes-spe-core.S`, `aes-spe-regs.h`, and 4K tables; exposed through `aes.h` for the SPE backend. Risks/study notes: endian-specific pointer motion is encoded in macros, so little-endian review needs extra care; CTR handles partial tails bytewise, while CBC decrypt processes blocks in reverse to preserve IV chaining.
