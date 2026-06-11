# Research: sources/bpf-next/drivers/crypto/intel/ixp4xx/ixp4xx_crypto.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/ixp4xx/ixp4xx_crypto.c`
Purpose: full Intel IXP4xx NPE-C crypto driver implementing async skcipher and authenc AEAD algorithms on top of the IXP NPE and queue manager.

Important symbols/configuration:
- Hardware/NPE descriptors:
  - `struct buffer_desc`
  - `struct crypt_ctl`
- Per-request contexts:
  - `struct ablk_ctx`
  - `struct aead_ctx`
- Per-transform context: `struct ixp_ctx` with separate encrypt/decrypt SA state, fallback tfm, keys, completion, and `configuring` refcount.
- Firmware/config constants: `NPE_OP_*`, `MOD_*`, `CIPH_*`, queue lengths, descriptor flags.
- Key setup and SA programming:
  - `setup_cipher()`
  - `setup_auth()`
  - `register_chain_var()`
  - `gen_rev_aes_key()`
- Runtime request path:
  - `ablk_perform()`
  - `aead_perform()`
  - `one_packet()` completion handler
- Driver lifecycle:
  - `init_ixp_crypto()`, `release_ixp_crypto()`
  - `ixp_crypto_probe()`, `ixp_crypto_remove()`

Dependencies:
- Linux Crypto API internals for `skcipher` and `aead`.
- IXP4xx NPE/QMGR APIs (`npe_*`, `qmgr_*`).
- DMA pools and coherent memory for descriptors/context.
- Device tree phandles `intel,npe-handle`, `queue-rx`, `queue-txready`, with a legacy hardcoded fallback path.

Integration role:
- Registers block ciphers:
  - DES/3DES CBC/ECB
  - AES CBC/ECB/CTR
  - RFC3686 CTR(AES)
- Registers authenc AEADs using HMAC-MD5/HMAC-SHA1 paired with DES/3DES/AES CBC.
- Uses software fallback for unsupported or awkward cases, notably multi-SG skcipher requests and AES-192 on some paths via generic fallback tfms.

Risks:
- Descriptor pool setup is lazy inside `get_crypt_desc()` under spinlock and can fail transiently, surfacing as `NULL`/`-ENOMEM`.
- `NPE_QLEN_TOTAL` emergency descriptors are shared global state; exhaustion returns `NULL`/`-EAGAIN`.
- Several request paths assume `sg_virt()` access for SG segments in DMA setup; that only works for directly addressable SG memory.
- AES capability is firmware-version-gated (`support_aes`); unsupported algorithms are skipped at registration time.
- Not-in-place and scattered AEAD/HMAC handling has multiple cleanup branches and manual tag copying, so error-path correctness is important.
- Completion dispatch uses `BUG()` on unexpected `ctl_flags`, making descriptor corruption fatal.

Study notes:
- The driver is split between “configure SA in hardware context memory” and “queue packet descriptors”.
- `configuring` plus `completion` serializes async SA setup side-effects before request submission.
- CTS/modern AEAD modes are absent; this is older authenc-centric Crypto API coverage.
