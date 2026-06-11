# Research: sources/bpf-next/drivers/crypto/atmel-authenc.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-authenc.h`
- Purpose: small interface header for the Atmel AES/SHA cooperation used to implement `authenc(hmac(...),cbc(aes))` via the SHA engine’s HMAC support.
- Important symbols/configuration: declares `atmel_sha_authenc_ctx`, callback type `atmel_aes_authenc_fn_t`, spawn/free/setkey/schedule/init/final/abort entry points, and pulls in SHA flag definitions from `atmel-sha-regs.h`.
- Dependencies: only active when `CONFIG_CRYPTO_DEV_ATMEL_AUTHENC` is enabled; depends on crypto authenc/hash headers and the SHA register header.
- Integration role: decouples `atmel-aes.c` from the internals of `atmel-sha.c` while still letting AES borrow SHA for protocol-layer auth.
- Risks: this is an internal subsystem contract, not a generic API; callback semantics include both status and async/sync origin, so mismatched implementations would break completion behavior.
- Study notes: the header makes clear that authenc support is implemented by composing two hardware blocks rather than by a monolithic AES AEAD engine.
