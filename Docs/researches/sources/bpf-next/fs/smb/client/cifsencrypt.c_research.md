# Research: sources/bpf-next/fs/smb/client/cifsencrypt.c

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsencrypt.c`
- Purpose: implements hashing/signing helpers and NTLMv2 authentication material generation for CIFS/SMB session setup.
- Important symbols: `__cifs_calc_signature()`, `cifs_sig_iter()`, `build_avpair_blob()`, `find_next_av()`, `find_av_name()`, `find_timestamp()`, `calc_ntlmv2_hash()`, `setup_ntlmv2_rsp()`, `calc_seckey()`, `cifs_crypto_secmech_release()`.
- Dependencies/config: uses kernel crypto APIs for MD5, HMAC-SHA256, AES-CMAC, ARC4, AEAD; behavior depends on `server->negflavor`, `ses->auth_key`, `ses->ntlmssp`, and `fips_enabled`.
- Integration role: feeds request signing and NTLM session setup, including parsing server AV pairs from NTLMSSP challenge blobs and constructing the client NTLMv2 response plus session key.
- Risks/study notes: authentication blob ownership is subtle because `set_auth_key_response()` replaces `ses->auth_key.response`; callers must track old buffers (`tiblob`) carefully. FIPS mode disables NTLMv2/RC4-based flows, so error paths here are operationally significant for mount negotiation.
