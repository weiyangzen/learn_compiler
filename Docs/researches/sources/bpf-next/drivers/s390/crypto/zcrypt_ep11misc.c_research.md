# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_ep11misc.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_ep11misc.c`
Purpose: EP11 helper implementation for keyblob validation/parsing, EP11 CPRB/ASN.1 payload construction, card/domain queries, AES key generation/import, wrap/unwrap, protected-key derivation, and APQN filtering. Important symbols: `ep11_kb_split`, `ep11_kb_decode`, `ep11_check_*`, `alloc_cprbmem`, `prep_head`, `prep_urb`, `check_reply_pl`, `ep11_query_info`, `ep11_get_card_info`, `ep11_get_domain_info`, `_ep11_genaeskey`, `ep11_genaeskey`, `ep11_cryptsingle`, `_ep11_unwrapkey`, `_ep11_wrapkey`, `ep11_clr2keyblob`, `ep11_kblob2protkey`, `ep11_findcard2`, plus mempool and `def_iv`. Dependencies/integration: uses `zcrypt_send_ep11_cprb`, `ap_is_se_guest`, EP11 structs/constants from `zcrypt_ep11misc.h`, and is surfaced to sysfs and pkey flows via exported symbols. Risks/study notes: ASN.1 encoding/parsing is hand-rolled and length-limited, several helpers use fixed-size local buffers and protocol assumptions, `def_iv` is constant because this is device-side key transport rather than general ciphertext handling, and keyblob decoding intentionally supports both old overlayed-header blobs and newer header-prefixed blobs.
