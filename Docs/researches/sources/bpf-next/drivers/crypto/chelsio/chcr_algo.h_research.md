# Research: sources/bpf-next/drivers/crypto/chelsio/chcr_algo.h

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/chcr_algo.h`
Hardware-format and crypto-helper header for CHCR: it defines key-context bitfield macros, WR/CPL fill macros, hash/AES constants, small parameter structs, SHA init vectors, `get_space_for_phys_dsgl()`, and the local AES S-box helper used for reverse-round-key generation. Important configuration points are `FILL_*` macros, `CIPHER_TRANSHDR_SIZE`/`HASH_TRANSHDR_SIZE`, subtype/auth-size enums, and `copy_hash_init_values()`; these are consumed throughout `chcr_algo.c` and effectively encode the ABI to Chelsio firmware. Dependencies are Linux SHA constants and local CPL/TLS field macros from included headers; risks are mostly silent mispacking/endian issues because nearly all hardware commands are synthesized here. Study note: treat this file as the canonical map from crypto-mode intent to on-wire/firmware bit layout.
