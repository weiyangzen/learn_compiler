# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-cmac.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-cmac.c`
Purpose: async ahash implementation for `cmac(aes)` atop CCP AES engine. Important symbols: `ccp_do_cmac_update()`, `ccp_aes_cmac_setkey()`, export/import state, `ccp_register_aes_cmac_algs()`. Dependencies: software AES key expansion/encrypt helpers for deriving `K1`/`K2`, scatterwalk/SG-table building, `ccp_crypto_enqueue_request()`. Integration role: builds chained SG input from buffered partial block, incoming data, and optional `0x80` padding; submits AES-CMAC commands with derived CMAC subkeys. Risks/study notes: CMAC key derivation is partly software and stores both derived keys and raw AES key in context; request completion frees SG table unconditionally; null-message handling and “cannot do zero length final” buffering are core semantics to verify.
