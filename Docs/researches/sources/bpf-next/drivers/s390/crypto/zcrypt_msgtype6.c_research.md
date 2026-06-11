# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype6.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype6.c`
Purpose: core message-type-6 bridge for CEXxC/CEXxP, translating ICA RSA, generic CCA CPRBs, EP11 URBs, and RNG requests into AP messages and decoding type 86 replies back to callers. Important symbols: `speed_idx_cca`, `speed_idx_ep11`, `icamex_msg_to_type6mex_msgx`, `icacrt_msg_to_type6crt_msgx`, `xcrb_msg_to_type6cprb_msgx`, `xcrb_msg_to_type6_ep11cprb_msgx`, reply converters, `prep_cca_ap_msg`, `prep_ep11_ap_msg`, `prep_rng_ap_msg`, and the two registered `zcrypt_ops` variants. Dependencies/integration: depends on `zcrypt_cca_key.h` for RSA key serialization, `zcrypt_error.h` for reply-code mapping, AP queueing/cancel/completion primitives, and is the transport substrate used by both `zcrypt_ccamisc` and `zcrypt_ep11misc`. Risks/study notes: the file does a lot of manual size/alignment arithmetic and unaligned field casting, overwrites request domains with the queue domain for non-admin operations, maps some admin retries from `-EAGAIN` to `-EIO`, and can force queues offline on unexpected response shapes.
