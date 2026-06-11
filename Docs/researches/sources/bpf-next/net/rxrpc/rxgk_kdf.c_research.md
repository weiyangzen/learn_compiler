# Research: sources/bpf-next/net/rxrpc/rxgk_kdf.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxgk_kdf.c`
- Purpose: derives transport and usage keys for RxGK. `rxgk_derive_transport_key()` computes TK from connection identity and key number, `rxgk_set_up_ciphers()` derives AEAD/HMAC instances for client/server packet and response directions, `rxgk_generate_transport_key()` wraps allocation plus expiry/bytelife setup, and `rxgk_set_up_token_cipher()` builds the decryptor for response tokens.
- Integration/risk/study: depends on `crypto_krb5_*` KDF/encryption helpers and on connection role/security level. The usage constants (`RXGK_CLIENT_ENC_PACKET`, `...MIC...`, `...RESPONSE`, `...TOKEN`) are protocol-critical; an incorrect constant or client/server branch would silently break interoperability.
