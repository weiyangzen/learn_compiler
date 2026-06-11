# Research: sources/bpf-next/arch/sparc/crypto/aes_glue.c

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/crypto/aes_glue.c`
Purpose: CryptoAPI skcipher glue for SPARC64 AES opcodes. Important symbols: `struct aes_ops`, per-keysize op tables, `crypto_sparc64_aes_ctx`, `aes_set_key_skcipher()`, ECB/CBC/CTR handlers, `sparc64_has_aes_opcode()`, module init/exit. Dependencies: runtime `sparc64_elf_hwcap`, `%asr26` `CFR_AES`, external opcode helpers such as `aes_sparc64_ecb_encrypt_128`, CryptoAPI walk helpers, FPU state control via `fprs_write(0)`. Integration role: registers accelerated `ecb(aes)`, `cbc(aes)`, and `ctr(aes)` implementations with architecture-specific priority. Risks/study notes: key expansion and opcode helpers are external and trusted; correctness of partial CTR handling depends on `ctr_crypt_final()`. Clearing FPRS after use is essential to avoid leaking FPU state assumptions across kernel code.
