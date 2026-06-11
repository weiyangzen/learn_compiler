## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.c`
Purpose: implements EIP93 async AEAD `authenc` paths, mostly HMAC+{AES,DES,3DES} in CBC and HMAC+AES in RFC3686 CTR, plus request completion plumbing.  
Important symbols/configuration: `eip93_aead_setkey()`, `eip93_aead_setauthsize()`, `eip93_aead_encrypt()/decrypt()`, `eip93_aead_crypt()`, and the many `eip93_alg_template` instances that advertise Linux crypto names and driver names.  
Dependencies: Linux AEAD/authenc helpers, DES/AES key validators, `eip93_set_sa_record()`, `eip93_hmac_setkey()`, DMA helpers, descriptor submission via `eip93_send_req()`.  
Integration role: fills `struct sa_record` for combined cipher+hash offload, sets per-request `eip93_cipher_reqctx`, and relies on `eip93-main.c` for registration and interrupt-driven completion.  
Risks/study notes: decrypt mutates shared `ctx->sa_record` direction/copy bits and encrypt does not visibly restore them; SA record DMA mapping is done per request but only unmapped in `cra_exit`; AAD length is cached in `ctx->assoclen` and later requests with a different `assoclen` fail by design.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aead.h`
Purpose: extern declarations for EIP93 AEAD algorithm templates plus the AEAD completion hook.  
Important symbols/configuration: exported template names cover CBC AES/DES/3DES, RFC3686 AES, plus declarations for CTR-AES and `ecb(null)` authenc variants.  
Dependencies: requires `struct eip93_alg_template` and `struct crypto_async_request` from other local headers.  
Integration role: consumed by `eip93-main.c` to build the registration table.  
Risks/study notes: several externs declared here are not defined in the visible `eip93-aead.c` subset (`*_ctr_aes`, `*_ecb_null`), so this header spans code outside the provided slice or may contain stale declarations.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-aes.h`
Purpose: small declaration header for AES skcipher templates.  
Important symbols/configuration: `eip93_alg_ecb_aes`, `eip93_alg_cbc_aes`, `eip93_alg_ctr_aes`, `eip93_alg_rfc3686_aes`.  
Dependencies: only `struct eip93_alg_template`.  
Integration role: lets `eip93-main.c` register AES cipher algorithms without including the implementation file.  
Risks/study notes: no logic here; it is purely part of the module’s algorithm inventory surface.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.c`
Purpose: implements async skcipher offload for DES/3DES/AES ECB/CBC/CTR/RFC3686.  
Important symbols/configuration: `eip93_skcipher_setkey()`, `eip93_skcipher_crypt()`, `eip93_skcipher_encrypt()/decrypt()`, result handler, and algorithm templates with Linux crypto registration metadata.  
Dependencies: AES/DES key validation, request validation from `eip93-common.c`, DMA mapping, descriptor submission, and template flags sourced from `eip93-main.h`.  
Integration role: builds request context for the generic descriptor path; `eip93-main.c` registers these algorithms and dispatches completions back through `eip93_skcipher_handle_result()`.  
Risks/study notes: decrypt sets `EIP93_SA_CMD_DIRECTION_IN` in the shared SA record and encrypt does not visibly clear it; SA record DMA mapping appears per-request but unmapping is deferred to `cra_exit`; ECB/CBC enforce block-multiple lengths in software before submission.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-cipher.h`
Purpose: common runtime structs and APIs shared by EIP93 cipher and AEAD code.  
Important symbols/configuration: `struct eip93_crypto_ctx`, `struct eip93_cipher_reqctx`, and prototypes for `check_valid_request()`, `eip93_send_req()`, `eip93_unmap_dma()`, `eip93_handle_result()`.  
Dependencies: includes `eip93-main.h` for core device, descriptor, and algorithm definitions.  
Integration role: this is the central request/ctx ABI between `eip93-cipher.c`, `eip93-aead.c`, and `eip93-common.c`.  
Risks/study notes: `eip93_crypto_ctx` mixes per-TFM state for plain ciphers and AEAD, including mutable SA metadata such as `assoclen` and `authsize`, so shared-state correctness matters.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.c`
Purpose: shared low-level engine support: error decoding, descriptor ring manipulation, scatterlist validation/copying, SA record setup, DMA submission, completion cleanup, and HMAC precompute.  
Important symbols/configuration: `eip93_parse_ctrl_stat_err()`, `eip93_put_descriptor()/get_descriptor()`, `check_valid_request()`, `eip93_set_sa_record()`, `eip93_send_req()`, `eip93_unmap_dma()`, `eip93_handle_result()`, `eip93_hmac_setkey()`.  
Dependencies: Linux DMA/scatterlist APIs, crypto hash APIs for HMAC prehashing, ring/device types from `eip93-main.h`, and register/bitfield macros from `eip93-regs.h`.  
Integration role: all EIP93 skcipher, AEAD, and HMAC setup flow through this file; it is the driver’s descriptor/DMA core.  
Risks/study notes: `check_valid_request()` can allocate temporary SG copies for alignment, but some error exits after partial allocation do not visibly free prior copies; `eip93_send_req()` does not check `idr_alloc()` failure before encoding the ID into `user_id`; SA state DMA mappings are set up as `DMA_TO_DEVICE` but later unmapped as `DMA_FROM_DEVICE`, which is worth reviewing because the engine both consumes and updates state.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.h`
Purpose: declaration header for EIP93 shared helpers.  
Important symbols/configuration: prototypes for descriptor access, SA record initialization, status-word error parsing, and HMAC precompute.  
Dependencies: depends on local core types but intentionally keeps includes minimal.  
Integration role: imported by cipher, AEAD, hash, and main code to reuse common engine logic.  
Risks/study notes: interface is small but performance-critical; most driver behavior routes through these helpers.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-des.h`
Purpose: declaration header for DES/3DES skcipher templates.  
Important symbols/configuration: `eip93_alg_ecb_des`, `eip93_alg_cbc_des`, `eip93_alg_ecb_des3_ede`, `eip93_alg_cbc_des3_ede`.  
Dependencies: only `struct eip93_alg_template`.  
Integration role: used by `eip93-main.c` for algorithm registration.  
Risks/study notes: no logic; just exports the DES-facing algorithm surface.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.c`
Purpose: implements async hash and HMAC offload for MD5, SHA1, SHA224, and SHA256 on EIP93.  
Important symbols/configuration: request lifecycle is `eip93_hash_init/update/final/finup/digest/export/import`; HMAC key setup is `eip93_hash_hmac_setkey()`; `eip93_send_hash_req()` emits descriptors; `__eip93_hash_init()` contains the special HMAC final-block workaround.  
Dependencies: Linux ahash API, digest constants/zero-message digests, DMA mapping, descriptor ring submission, and shared HMAC setup from `eip93-common.c`.  
Integration role: provides both base hashes and HMACs, and is also used indirectly by `eip93_hmac_setkey()` callers in AEAD setup through self-hosted `*-eip93` hash algorithms.  
Risks/study notes: the code explicitly works around hardware limitations for zero-length hashing and multi-block HMAC by delaying `CMD_HMAC` until the last descriptor; request-scoped DMA objects are managed carefully, but the same TO-device / FROM-device SA-state direction asymmetry is visible here too.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.h`
Purpose: shared structs and externs for EIP93 hash/HMAC code.  
Important symbols/configuration: `struct eip93_hash_ctx` stores device flags plus precomputed `ipad/opad`; `struct eip93_hash_reqctx` embeds DMA-aligned SA records/state and a 64-byte staging buffer; `struct eip93_hash_export_state` is the import/export ABI.  
Dependencies: `sha2.h` for block sizes, plus local core/register headers.  
Integration role: defines the memory layout that `eip93-hash.c` depends on for DMA-safe hashing and state serialization.  
Risks/study notes: comments emphasize DMA alignment and 64-byte block accumulation; this structure layout is effectively hardware-facing ABI.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.c`
Purpose: top-level EIP93 platform driver: probes hardware, initializes rings/registers, registers crypto algorithms, handles IRQ/tasklet completions, and tears everything down.  
Important symbols/configuration: `eip93_algs[]` is the registration manifest; `eip93_register_algs()/unregister_algs()` gate algorithms by hardware option bits; `eip93_handle_result_descriptor()` routes completions by descriptor flags; `eip93_initialize()` programs clocks, thresholds, and ring mode.  
Dependencies: platform/OF/IRQ infrastructure, ring/DMA helpers from `eip93-common.c`, algorithm templates from cipher/hash/AEAD files, and the register map in `eip93-regs.h`.  
Integration role: binds everything together into the Linux crypto framework and provides the interrupt-driven completion path for all EIP93 operations.  
Risks/study notes: `devm_request_threaded_irq()` return value is assigned but not checked before continuing probe; global static algorithm templates are mutated with per-device pointers, so multiple EIP93 instances would share writable registration state; completion dispatch relies on `desc_flags` tagging from submission helpers.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-main.h`
Purpose: core EIP93 constants, flag macros, ring/device structs, and algorithm-template definition.  
Important symbols/configuration: algorithm/mode/operation bitmasks, descriptor flag bits, `IS_*` helpers, `struct eip93_device`, `struct eip93_ring`, `enum eip93_alg_type`, and `struct eip93_alg_template`.  
Dependencies: Linux crypto internal headers, bitfield helpers, IRQ types.  
Integration role: this is the common contract shared by every EIP93 source file.  
Risks/study notes: flags are heavily overloaded across cipher/hash/AEAD code; `struct eip93_alg_template` embeds a live `eip93` pointer inside global algorithm objects, which is convenient but hostile to multi-instance isolation.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-regs.h`
Purpose: hardware register and bitfield map for EIP93, plus packed hardware-facing descriptor/state/SA-record structs.  
Important symbols/configuration: PE control/status bits, ring registers, interrupt registers, SA command fields, option/revision bits, and packed `struct sa_record`, `struct sa_state`, `struct eip93_descriptor`.  
Dependencies: standard bitfield macros and consumers in all EIP93 `.c` files.  
Integration role: defines the ABI between driver memory and the engine’s DMA/register interface.  
Risks/study notes: the `user_id` split into high 16-bit descriptor flags and low 16-bit IDR slot is central to async completion on 64-bit systems; packed structs and bit encodings are ABI-sensitive; there are spelling inconsistencies like `CHIPER`/`LENGHT`, but they are internal macro names.

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel.c`
Purpose: full SafeXcel EIP97/EIP197 driver, covering hardware probing, firmware loading, TRC cache setup, ring/IRQ/workqueue management, request dequeueing, result handling, and algorithm registration.  
Important symbols/configuration: `safexcel_probe_generic()`, `safexcel_hw_init()`, `eip197_trc_cache_*()` helpers, `eip197_load_firmwares()`, `safexcel_dequeue()`, `safexcel_handle_result_descriptor()`, and the large `safexcel_algs[]` registry spanning many algorithms and modes.  
Dependencies: PCI/platform infrastructure, firmware loader, DMA pools, per-ring threaded IRQs, workqueues, Linux crypto framework, and a large register/ABI surface from `safexcel.h`.  
Integration role: this is the higher-end sibling driver to EIP93; it discovers hardware capabilities, wires per-ring async execution, and exposes a much broader crypto feature set.  
Risks/study notes: global static algorithm templates are mutated with `priv`, so multi-device probing can overwrite shared state; PCI MSI vectors are allocated but no matching `pci_free_irq_vectors()` is visible; firmware fallback, cache probing, and ring batching make this file the main control-plane study target.

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel.h`
Purpose: master header for SafeXcel EIP97/EIP197 support, defining register offsets, firmware constants, packed descriptor/context formats, hardware capability flags, runtime structs, and algorithm externs.  
Important symbols/configuration: register-access macros like `EIP197_HIA_*`, packed descriptors (`safexcel_command_desc`, `safexcel_result_desc`, `result_data_desc`), `struct safexcel_context_record`, runtime structs (`safexcel_ring`, `safexcel_crypto_priv`, `safexcel_context`), and the large extern algorithm inventory.  
Dependencies: Linux crypto APIs, SHA family headers, DMA/driver consumers throughout the SafeXcel implementation.  
Integration role: this is both the hardware ABI definition and the internal software ABI for the SafeXcel driver family.  
Risks/study notes: many packed structs and bitfields are directly hardware-facing and must remain layout-stable; like EIP93, algorithm templates carry mutable per-device pointers in global objects; the breadth of extern declarations shows this header spans a much larger implementation set than the provided `safexcel.c` alone.
