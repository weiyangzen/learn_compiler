# Research: sources/bpf-next/drivers/crypto/bcm/cipher.c

Source group: `group-001223-b194606069ed`
Grouped report: `Docs/researches/groups/group-001223-b194606069ed_research.md`

## `sources/bpf-next/drivers/crypto/bcm/cipher.c`
- Purpose: main Broadcom iProc/SPU symmetric crypto driver implementation. It glues the kernel crypto API to mailbox-submitted SPU request/response messages for skcipher, ahash/HMAC, and AEAD/authenc operations.
- Important symbols: global `iproc_priv` is the device-wide singleton; `driver_algs[]` enumerates all exported algorithms; `spu_functions_register()` installs the SPU-M vs SPU2 function table; `handle_skcipher_req()`, `handle_ahash_req()`, and `handle_aead_req()` build chunked SPU mailbox messages; `spu_rx_callback()` is the asynchronous completion hub.
- Core mechanism: requests are chunked to fit hardware payload limits, converted into mailbox-backed SG request/response messages, and submitted on a selected mailbox channel with round-robin `select_channel()`. Response handlers update per-request progress and either submit the next chunk or complete the crypto API request.
- Dependencies: mailbox framework (`brcm-message`, `mbox_client`), crypto API internals, numerous SPU/SPUM/SPU2 helper entry points from `spu.h`, `spum.h`, `spu2.h`, and local utilities from `util.h`. Device-tree matching determines SPU type/subtype and BCM-header usage.
- Integration role: `bcm_spu_probe()` reads DT resources/mailboxes, chooses SPU/SPU2 function implementations, initializes counters/debugfs, and registers a large algorithm surface including AES/DES/3DES skcipher, many HMAC/hash variants, GCM/CCM/RFC4106/RFC4543 AEAD, and authenc combinations.
- Risks: the entire driver is built around a single global `iproc_priv`, so it is not naturally multi-device-safe. Request paths do many per-chunk dynamic SG allocations and copies, especially for hash and AEAD, which can add memory pressure and latency. Incremental hashing on unsupported hardware falls back to software by copying SG data into temporary linear buffers.
- Notable code risk: `aead_do_fallback()` prepares a local `subreq` but then calls `crypto_aead_encrypt(req)` / `crypto_aead_decrypt(req)` on the original request object rather than `subreq`; that looks inconsistent with the setup and is worth validating.
- Study notes: this file mixes protocol formatting, transport submission, crypto-session management, and statistics/debugging. For reading, it is easiest to follow one path at a time: algorithm registration, then request enqueue/build, then mailbox completion.
