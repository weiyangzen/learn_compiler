# Research: sources/bpf-next/security/keys/trusted-keys/trusted_dcp.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_dcp.c`
- Purpose: DCP-backed trusted-key backend implementing its own blob format using a hardware-bound AES key plus AES-GCM payload encryption.
- Important symbols/config: `struct dcp_blob_fmt`, module params `dcp_use_otp_key` and `dcp_skip_zk_test`, helpers `do_dcp_crypto()`, `do_aead_crypto()`, `trusted_dcp_seal()`, `trusted_dcp_unseal()`, `test_for_zero_key()`, `dcp_trusted_key_ops`.
- Dependencies: DCP PAES skcipher `"ecb-paes-dcp"`, generic `"gcm(aes)"`, hardware key selection constants, and the common trusted-key payload.
- Integration role: provides a backend when hardware sealing is not native; it wraps a randomly generated blob-encryption key using the DCP device key and stores an authenticated encrypted payload.
- Risks: security depends on the custom blob format and zero-key self-test; authenticated payload length and format version must match exactly on unseal; backend is non-migratable and device-bound by design.
- Study notes: the large comment block is the authoritative format description; compare this backend with CAAM/TEE/TPM to see which ones rely on native secure storage versus a software-defined wrapper format.
