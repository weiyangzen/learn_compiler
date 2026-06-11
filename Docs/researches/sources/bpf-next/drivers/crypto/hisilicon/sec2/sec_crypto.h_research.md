# Research: sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.h

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.h`
Purpose: SEC hardware ABI header. It defines cipher/auth enums, descriptor type identifiers, status parsing structure, and the packed BD type2/type3 submission/completion layouts consumed by `sec_crypto.c`.

Important symbols/configuration: `SEC_AIV_SIZE`, `SEC_IV_SIZE`, `SEC_MAX_KEY_SIZE`, algorithm enums (`sec_calg`, `sec_hash_alg`, `sec_cmode`), and the descriptor structs `sec_sqe_type2`, `sec_sqe`, `sec_sqe3`. Bitfield comments are the main documentation for descriptor encoding.

Dependencies: Linux integer/endian types and `struct hisi_qm` for registration prototypes. The rest of the data model depends on private definitions in `sec.h`.

Integration role: `sec_crypto.c` writes these structures directly before queue submission, and completion callbacks decode `done_flag`, `tag`, and `error_type` through this ABI. Any hardware-version split in the C file is anchored here.

Risks: descriptor structs are layout-sensitive and effectively part of the device ABI. Changes must preserve packing/alignment and bit positions exactly. Several enums overlap numerically in hardware-specific ways, so misuse across modes can silently program the wrong operation.

Study notes: read this alongside `sec_skcipher_bd_fill*()` and `sec_aead_bd_fill*()` in `sec_crypto.c`; that is where each field becomes concrete. The comments on `done_flag`, `auth_mac_key`, and address-type fields are especially important for debugging completions.
