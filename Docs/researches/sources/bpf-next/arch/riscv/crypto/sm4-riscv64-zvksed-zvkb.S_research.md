# Research: sources/bpf-next/arch/riscv/crypto/sm4-riscv64-zvksed-zvkb.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/sm4-riscv64-zvksed-zvkb.S`
Purpose: vectorized SM4 key expansion and single-block encrypt/decrypt backend.

Important symbols/configuration: exported `sm4_expandkey_zvksed_zvkb` and `sm4_crypt_zvksed_zvkb`; uses `vsm4k.vi` to derive round keys eight groups at a time and stores encrypt/decrypt schedules in forward/reverse order; `FAMILY_KEY` constant in `.rodata`.

Dependencies/integration: called from SM4 glue; assumes RV64 + V + `Zvksed` + `Zvkb`.

Risks: hard-coded family key and endian transforms via `vrev8`; reverse-order storage for decryption keys is ABI-relevant to caller expectations.

Study notes: `sm4_crypt_zvksed_zvkb` emits only one block operation, matching the cipher API registration.
