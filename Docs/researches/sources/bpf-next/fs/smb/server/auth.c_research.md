# Research: sources/bpf-next/fs/smb/server/auth.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/auth.c`
- Purpose: core authentication, signing, key-derivation, preauth-hash, and message encryption logic for ksmbd.
- Important symbols: static `NEGOTIATE_GSS_HEADER`; NTLMv2 path via `calc_ntlmv2_hash()`, `ksmbd_auth_ntlmv2()`, NTLMSSP blob decode/build helpers; Kerberos bridge `ksmbd_krb5_authenticate()`; signing functions `ksmbd_sign_smb2_pdu()` and `ksmbd_sign_smb3_pdu()`; KDF functions for SMB3 signing/encryption keys; `ksmbd_gen_preauth_integrity_hash()`; AEAD path `ksmbd_crypt_message()`.
- Dependencies: Linux crypto APIs (HMAC-MD5/SHA256, SHA512, AES-CMAC, AEAD GCM/CCM, ARC4), FIPS gate, Unicode conversion helpers, session/connection management, IPC bridge for Kerberos/userspace auth, crypto context pool, SMB protocol helpers/macros.
- Integration role: sits on the hot path of SMB2 SESSION_SETUP, signing verification/generation, SMB 3.x key schedule, and transform-header encryption/decryption.
- Risks: several security-sensitive manual parsers validate offsets/lengths against `blob_len`; any missed bound check would be severe. NTLMv2 is disabled in FIPS mode. `ksmbd_build_ntlmssp_challenge_blob()` uses the NetBIOS name for multiple AV pairs, which is protocol-driven but easy to misread. `ksmbd_init_sg()` handles vmalloc-backed iov pages manually, so scatterlist construction bugs would break crypto or corrupt memory.
- Study notes: SMB 3.0 and 3.1.1 derive keys from different labels/contexts; 3.1.1 binds to preauth hash. Encryption key length switches between 128- and 256-bit based on negotiated cipher. Kerberos support is a userspace-assisted path, not in-kernel ticket validation.
