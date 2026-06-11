# Research: sources/bpf-next/lib/crypto/arm/aes-cipher-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/aes-cipher-core.S`
ARM scalar AES round engine implementing `__aes_arm_encrypt` and `__aes_arm_decrypt` with T-table lookups and final-round special handling. The `do_crypt` macro loads round keys and state, disables interrupts, prefetches the table into L1 as side-channel hardening, runs round macros (`fround`/`iround`), optionally prefetches the inverse S-box for decryption final round, restores interrupts, and stores output. Dependencies are ARM assembler helpers, cacheline assumptions, exported lookup tables from generic AES C, and key schedule layout. Risks are the usual table-based timing leakage limits, correctness dependence on endian handling and interrupt save/restore macros, and the requirement that callers respect alignment constraints handled in `arm/aes.h`.
