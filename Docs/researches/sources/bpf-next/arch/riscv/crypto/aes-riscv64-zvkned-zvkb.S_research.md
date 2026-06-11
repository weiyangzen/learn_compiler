# Research: sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvkb.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvkb.S`
Purpose: vectorized AES-CTR backend using `Zvkned` plus `Zvkb`.

Important symbols/configuration: `aes_ctr32_crypt` constructs per-block counters in vectors, byte-reverses the low counter word for big-endian CTR semantics, encrypts generated counter blocks, XORs keystream, and writes back updated IV.

Dependencies/integration: called only from CTR glue; relies on `aes_begin` for round keys and on glue code to split at 32-bit counter overflow boundaries the assembly does not handle internally.

Risks: correctness depends on endian handling of the final 32-bit word and on caller honoring counter-overflow contract. Uses vector masks and fixed layout assumptions about 128-bit IV blocks.

Study notes: the `0x88` mask and `vrev8` operations explain how big-endian CTR is layered on little-endian vector arithmetic.
