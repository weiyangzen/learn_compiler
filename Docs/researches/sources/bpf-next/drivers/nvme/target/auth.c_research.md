# Research: sources/bpf-next/drivers/nvme/target/auth.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/target/auth.c`
- Purpose: Target-side DH-HMAC-CHAP authentication support, including per-host key management, DH group setup, challenge/response HMAC calculation, session-key derivation, and optional TLS PSK insertion.
- Important symbols/configuration:
  - `nvmet_auth_set_key` stores host/controller DHCHAP secrets and parsed hash IDs on `nvmet_host`.
  - `nvmet_setup_dhgroup` allocates/refreshes a kernel KPP transform for the selected DH group, generates private/public keys, and caches the public key in `ctrl->dh_key`.
  - `nvmet_setup_auth` binds host config to a controller session, selecting DH group/hash and extracting transformed keys; it skips auth when discovery/allow-any-host or when TLS keyid already exists and `reset` is false.
  - HMAC helpers `nvmet_auth_host_hash` and `nvmet_auth_ctrl_hash` compute the protocol responses over challenges, sequence numbers, TID, role strings, host NQN, and subsystem NQN.
  - `nvmet_auth_ctrl_sesskey` derives a DH session key; `nvmet_auth_insert_psk` converts it into a TLS PSK/digest and refreshes the TLS keyring entry when TCP TLS is enabled.
- Dependencies:
  - NVMe auth/keyring APIs (`nvme_auth_*`, `nvme_tls_psk_refresh`, `nvme_keyring`), kernel crypto KPP, random/base64 helpers, and target core structs.
  - `CONFIG_NVME_TARGET_TCP_TLS` gates TLS key attachment to the controller.
- Integration role:
  - Supplies the cryptographic backend for target-side fabrics authentication and for secure concatenation into TLS.
  - Works with configfs-provisioned host secrets and controller/session state kept on `nvmet_ctrl` / `nvmet_sq`.
- Risks / tricky areas:
  - Secret lifetime is security-sensitive: code uses `kfree_sensitive`, `memzero_explicit`, and key free helpers, but many buffers and state fields must remain synchronized across reset/re-auth paths.
  - `nvmet_setup_auth` conditionally reuses state (`ctrl->shash_id`, DH transforms, TLS keyid); partial failures must clear derived state correctly.
  - Challenge augmentation depends on DH mode and exact hash length checks; mismatches return generic failures that higher layers must map correctly.
- Study notes:
  - Focus on the data model first: static host secrets live in configfs/`nvmet_host`, per-controller DH and derived keys live in `nvmet_ctrl`, per-SQ transient challenge state lives in `nvmet_sq`.
  - The TLS PSK path is an extension layered on top of DHCHAP, not a separate authentication scheme here.
