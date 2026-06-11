# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype50.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_msgtype50.c`
Purpose: request/response codec and execution path for accelerator cards using message type 50 requests and type 80 replies for RSA modexp/CRT. Important symbols: request structs `type50_meb*`/`type50_crb*`, response `type80_hdr`, feature-class helpers `get_rsa_modex_fc`/`get_rsa_crt_fc`, conversion helpers, `zcrypt_msgtype50_receive`, and RSA ops in `zcrypt_msgtype50_ops`. Dependencies/integration: queue-side execution uses AP messaging, error conversion via `zcrypt_error.h`, and is selected by `zcrypt_cex4_queue_probe` for accelerator hardware. Risks/study notes: request building assumes exponent/modulus buffers match `inputdatalength`, CRT conversion applies `MSGTYPE_ADJUSTMENT` to specific operands per historical ABI, and malformed/short replies force the queue offline.
