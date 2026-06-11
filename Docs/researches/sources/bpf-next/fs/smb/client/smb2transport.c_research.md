# Research: sources/bpf-next/fs/smb/client/smb2transport.c

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smb2transport.c`
- Purpose: SMB2/SMB3 transport-side mechanics for request setup, MID allocation, signing-key lookup, message signing/verification, and AEAD crypto object allocation.
- Important symbols/configuration:
  - Signing key lookup differs by dialect:
    - `smb2_get_sign_key()` pulls the SMB2/2.1 session key (`ses->auth_key.response`).
    - `smb3_get_sign_key()` handles SMB3 multichannel by selecting either session signing key or per-channel signing key.
  - KDF path: `generate_key()`, `generate_smb30signingkey()`, `generate_smb311signingkey()`, and `generate_smb3signingkey()` derive signing/encryption/decryption keys from session key material and preauth hash.
  - Request setup: `smb2_seq_num_into_buf()`, `smb2_mid_entry_alloc()`, `smb2_get_mid_entry()`, `smb2_setup_request()`, `smb2_setup_async_request()`.
  - Signature paths: `smb2_calc_signature()` for HMAC-SHA256, `smb3_calc_signature()` for AES-CMAC, `smb2_sign_rqst()`, `smb2_verify_signature()`.
  - `smb3_crypto_aead_allocate()` lazily allocates GCM/CCM AEAD transforms based on negotiated cipher.
- Dependencies:
  - CIFS global locking/session lists (`cifs_tcp_ses_lock`, `pending_mid_q`).
  - Crypto helpers: HMAC-SHA256, AES-CMAC, AEAD allocators.
  - Request signing relies on `__cifs_calc_signature()` and request vector layout conventions.
- Integration role: this file sits beneath `smb2pdu.c`; once PDUs are assembled, these helpers assign message IDs, track in-flight requests, sign outgoing messages, and verify responses.
- Risks:
  - Multichannel key selection is subtle; binding vs established-channel logic changes which signing key is valid.
  - MID lifecycle and `revert_current_mid_from_hdr()` error paths are concurrency-sensitive.
  - Signature code assumes precise `rq_iov` layout, especially around RFC1002 length handling.
- Study notes: read this after `smb2pdu.c` to understand how a constructed SMB becomes a tracked, signed, replayable transport request.
