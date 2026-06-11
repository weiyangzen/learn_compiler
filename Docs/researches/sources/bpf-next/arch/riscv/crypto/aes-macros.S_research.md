# Research: sources/bpf-next/arch/riscv/crypto/aes-macros.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/aes-macros.S`
Purpose: reusable vector-AES macro library shared by the RISC-V AES assembly files.

Important symbols/configuration: `aes_begin` loads round keys and branches by key length; `aes_encrypt`, `aes_decrypt`, `aes_crypt` emit round instruction sequences for 128/192/256-bit keys. Assumes RV64 + V + `Zvkned`.

Dependencies/integration: included by all AES assembly backends; expects Linux `crypto_aes_ctx` round-key layout, including key length stored at offset 480 when `key_len` operand omitted.

Risks: hard-coded register usage (`v1-v15`, `t0/t1`) and key-layout assumptions couple it tightly to kernel AES context ABI. Any context layout change breaks assembly.

Study notes: this file captures most common AES round structure; reading it first makes the mode-specific assembly much easier.
