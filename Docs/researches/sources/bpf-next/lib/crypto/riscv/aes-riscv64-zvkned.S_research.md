# Research: sources/bpf-next/lib/crypto/riscv/aes-riscv64-zvkned.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/aes-riscv64-zvkned.S`
RISC-V vector AES single-block encrypt/decrypt implementation using Zvkned and shared `aes-macros.S`; `aes_encrypt_zvkned` and `aes_decrypt_zvkned` select 128/192/256-bit schedules via `aes_begin`. Dependencies are RV64 vector crypto extensions and the external macro file; risk is low-to-moderate, mainly around key-length dispatch and correctness of macro contract with `key_len`.
