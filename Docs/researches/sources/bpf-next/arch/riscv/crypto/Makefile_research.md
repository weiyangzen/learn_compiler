# Research: sources/bpf-next/arch/riscv/crypto/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/Makefile`
Purpose: object composition for accelerated AES and SM4 modules.

Important symbols/configuration: `aes-riscv64.o` is a multi-object composite of glue and three assembly implementations; `sm4-riscv64.o` combines glue plus one assembly file.

Dependencies/integration: driven by `CONFIG_CRYPTO_AES_RISCV64` and `CONFIG_CRYPTO_SM4_RISCV64`.

Risks: link composition assumes symbol boundaries and feature partitioning across the assembly objects.

Study notes: useful map of which assembly file implements which AES mode family.
