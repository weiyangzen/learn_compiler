## `sources/bpf-next/drivers/crypto/caam/caamalg_qi2.c`
Purpose: DPAA2/DPSECI-backed CAAM crypto driver implementing Linux crypto API `skcipher`, `aead`, and `ahash` transforms over the QI2 enqueue/dequeue path, plus device bring-up/teardown and per-CPU response processing.

- Important symbols:
  - `struct caam_ctx` is the per-session symmetric/AEAD context: preallocated flow contexts (`flc[]`), key buffer, DMA addresses, auth/encryption `alginfo`, auth tag size, and XTS fallback state.
  - `struct caam_hash_ctx` / `struct caam_hash_state` mirror that for async hash state machines.
  - `driver_algs[]`, `driver_aeads[]`, `driver_hash[]` are the registration tables; they are heavily capability-gated at probe time via `priv->sec_attr`.
  - `qi_cache` is a global `kmem_cache` used for hot-path extended descriptors (`aead_edesc`, `skcipher_edesc`, `ahash_edesc`), bounded by `CAAM_QI_MEMCACHE_SIZE`.
  - `dpaa2_caam_enqueue()` is the core submission ABI: it wraps a frame-list (`fd_flt`), maps it, sets FLC, and enqueues to a per-CPU DPAA2 Tx FQ.

- Descriptor/configuration flow:
  - `*_set_sh_desc()` routines build shared descriptors with helpers from `caamalg_desc.h` / `caamhash_desc.h`; they decide inline-vs-pointer key loading based on descriptor budget (`desc_inline_query`, `CAAM_DESC_BYTES_MAX`, algorithm-specific descriptor lengths).
  - AEAD key setup handles special layouts for RFC3686, RFC4106, RFC4543, GCM, and ChaCha20-Poly1305; XTS enables software fallback for unsupported eras/key shapes.
  - Hash setup uses four FLCs per transform (`UPDATE`, `UPDATE_FIRST`, `FINALIZE`, `DIGEST`) and a function-pointer state machine in `caam_hash_state`.

- Dependencies/integration:
  - Depends on DPAA2 MC/IO objects (`dpseci_*`, `dpaa2_io_*`, `dpaa2_fd`, `dpaa2_fl_entry`) and CAAM descriptor constructors.
  - Probe path wires MC portal allocation, DPSECI attribute discovery, congestion notifications, per-CPU NAPI/DPIO response queues, then registers crypto algorithms into `/proc/crypto`.
  - Completion path is NAPI-driven: dequeue -> `dpaa2_caam_process_fd()` -> request callback -> unmap/free -> crypto API completion.

- Risks:
  - Mapping/unmapping is spread across many success/failure branches; correctness depends on matching DMA direction and partial cleanup.
  - `CAAM_QI_MEMCACHE_SIZE` is a hard limit for SG tables plus inline IV storage; large SG fanout fails at runtime.
  - Hash request state is controlled by mutable function pointers (`update/final/finup`), so wrong transition handling would corrupt incremental hashing.
  - XTS behavior varies by SEC era and IV/key shape; fallback is mandatory in some cases and changes execution path substantially.
  - Global `qi_cache`/`hash_list`/static algorithm arrays imply shared module-wide state rather than per-device isolation.

- Study notes:
  - Read this as three layers: crypto transform setup, request/SG marshalling, then DPAA2 queue plumbing.
  - The probe/remove path is as important as the crypto paths; this file is also a DPSECI transport driver, not only an algorithm wrapper.

## `sources/bpf-next/drivers/crypto/caam/caamalg_qi2.h`
Purpose: Shared types/constants for the QI2 DPAA2 CAAM driver.

- Important symbols:
  - `struct dpaa2_caam_priv` is the device-global state: DPSECI versions/attributes, SEC capabilities, congestion memory, MC portal, IOMMU domain, per-CPU state, and debugfs root.
  - `struct dpaa2_caam_priv_per_cpu` holds per-CPU NAPI, request/response FQIDs, DPIO notification/store objects, and backpointer to `priv`.
  - `struct aead_edesc`, `skcipher_edesc`, `ahash_edesc` define the software-owned metadata paired with DMA-mapped SG tables.
  - `struct caam_flc` is the flow context + shared descriptor blob passed to hardware.
  - `struct caam_request` is the transport-facing request object used by `dpaa2_caam_enqueue()`.

- Configuration/constants:
  - `DPAA2_CAAM_STORE_SIZE=16` and `DPAA2_CAAM_NAPI_WEIGHT=512`; the comment makes the weight/store-size coupling explicit.
  - Congestion thresholds are hardcoded in bytes (`128 MiB` entry, `90%` exit).
  - `CAAM_QI_MEMCACHE_SIZE=512` constrains all hot-path edesc allocations.

- Integration role:
  - This header is the ABI between crypto operation builders in `caamalg_qi2.c` and the DPAA2 enqueue/dequeue transport.
  - It also exposes the only exported entry point here: `dpaa2_caam_enqueue()`.

- Risks/study notes:
  - The flexible-array edesc layouts assume callers compute SG/IV sizes exactly.
  - `caam_request` embeds a `skcipher_request fallback_req`, so request-size calculations in callers must account for fallback use.

## `sources/bpf-next/drivers/crypto/caam/caamhash.c`
Purpose: Job-ring CAAM async hash driver for the non-DPAA2 path, using `crypto_engine` and CAAM job descriptors instead of DPSECI frame lists.

- Important symbols:
  - `struct caam_hash_ctx` stores four shared descriptors (`update`, `update_first`, `fin`, `digest`), key material, DMA addresses for each descriptor, DMA directions, selected job ring device, context length, and `alginfo`.
  - `struct caam_hash_state` is the per-request incremental hash state, including buffered partial block data, running CAAM context, current state-machine function pointers, current `edesc`, and completion callback.
  - `driver_hash[]` registers SHA1/224/256/384/512, MD5, and AES-XCBC/CMAC templates.
  - `caam_hash_alloc()`, `caam_algapi_hash_init()`, and `caam_algapi_hash_exit()` manage registration lifetime.

- Descriptor/configuration behavior:
  - `ahash_set_sh_desc()` builds normal MDHA/HMAC descriptors using `cnstr_shdsc_ahash()`.
  - `axcbc_set_sh_desc()` and `acmac_set_sh_desc()` build class-1 symmetric-key hash descriptors with different key/context handling.
  - `ahash_setkey()` is era-sensitive: era >= 6 uses DKP/shared-descriptor split-key generation; older eras call `gen_split_key()`.
  - Incremental hashing uses a buffered state machine identical in shape to the QI2 file, but the transport is job-ring enqueue with optional `crypto_engine` backlog handling.

- Dependencies/integration:
  - Uses `jr.h` / `caam_jr_enqueue()` for submission, `caamhash_desc.h` for descriptor construction, and `crypto_engine` for queued backlog processing.
  - `caam_hash_cra_init()` allocates a job ring per transform (`caam_jr_alloc()`), so per-tfm ordering is tied to a specific JR.

- Risks:
  - DMA direction selection is subtle and algorithm-dependent (`dir`, `key_dir` differ for CMAC/XCBC vs MDHA/HMAC, and by era).
  - CMAC/XCBC preserve the last full block in software under some conditions; that buffering rule is security-relevant and easy to break.
  - Completion behavior splits between direct CAAM completion and `crypto_engine` finalization based on backlog state (`bklog`).
  - Shared-descriptor size math depends on `DESC_HASH_MAX_USED_LEN`; descriptor growth elsewhere could invalidate assumptions.

- Study notes:
  - Compare this file with `caamalg_qi2.c` hash support: the hash state logic is conceptually parallel, but transport/memory layout differs sharply.
  - AES-XCBC/CMAC are treated as hash algorithms but routed through class-1 cipher machinery.

## `sources/bpf-next/drivers/crypto/caam/caamhash_desc.c`
Purpose: Low-level shared-descriptor constructors for CAAM hash and symmetric-key-hash operations.

- Important symbols:
  - `cnstr_shdsc_ahash()` builds MDHA/HMAC descriptors for `INIT`, `UPDATE`, `FINALIZE`, and `INITFINAL`.
  - `cnstr_shdsc_sk_hash()` builds class-1 descriptors for XCBC/CMAC-style hashing.

- Key logic:
  - `cnstr_shdsc_ahash()` conditionally loads/imports HMAC key material, optionally restores prior context, executes the class-2 operation, consumes variable-length input, and stores either digest or updated running context.
  - For era < 6 it uses `append_key_as_imm()` with split-key padding; newer eras use `append_proto_dkp()`.
  - `cnstr_shdsc_sk_hash()` handles the “shared key/context already loaded” jump, restores context for update/finalize, and stores algorithm-specific state. XCBC additionally persists `K1` with `append_fifo_store()` on init.

- Dependencies/integration:
  - Consumed by both `caamhash.c` and the QI2 hash code in `caamalg_qi2.c`.
  - Relies on callers to have filled `alginfo` correctly (`algtype`, key pointers/DMA, padded key length, correct context length).

- Risks/study notes:
  - `import_ctx` and `state` must match the caller’s request phase; using the wrong combination would feed stale or uninitialized context to hardware.
  - Descriptor behavior is highly stateful but encoded as append-only command streams, so these functions are the right place to study CAAM programming model details.

## `sources/bpf-next/drivers/crypto/caam/caamhash_desc.h`
Purpose: Small companion header defining descriptor sizing helpers and prototypes for hash descriptor builders.

- Important symbols/configuration:
  - `DESC_AHASH_*_LEN` macros give byte budgets for update/update-first/final/digest shared descriptors.
  - `is_xcbc_aes()` is an inline classifier used by descriptor/build logic.
  - Prototypes expose `cnstr_shdsc_ahash()` and `cnstr_shdsc_sk_hash()`.

- Integration role:
  - Shared by both CAAM hash implementations; it centralizes size assumptions that upstream allocation logic depends on.

- Risks/study notes:
  - These constants are effectively part of the internal ABI between descriptor construction and descriptor-buffer allocation; mismatches would surface as buffer overruns or truncated descriptors.

## `sources/bpf-next/drivers/crypto/caam/caampkc.c`
Purpose: CAAM RSA `akcipher` implementation using direct job descriptors (no shared descriptors), with `crypto_engine` backlog support.

- Important symbols:
  - `struct caam_akcipher_alg caam_rsa` registers the `rsa-caam` transform with encrypt/decrypt/set-key/max-size/init/exit handlers.
  - `zero_buffer` is a module-global zero-filled buffer used to left-pad short RSA inputs up to modulus length.
  - `rsa_edesc_alloc()` builds per-request SG/padding metadata and the storage area for protocol data blocks plus job descriptor.
  - `set_rsa_pub_pdb()`, `set_rsa_priv_f1_pdb()`, `set_rsa_priv_f2_pdb()`, `set_rsa_priv_f3_pdb()` materialize the hardware PDB for each RSA key form.
  - Key parsing/setup lives in `caam_rsa_set_pub_key()`, `caam_rsa_set_priv_key()`, and `caam_rsa_set_priv_key_form()`.

- Behavior/integration:
  - Public operations use modulus `n` and exponent `e`; private operations support three CAAM key forms:
    - `FORM1`: `(n, d)`
    - `FORM2`: `(p, q, d)`
    - `FORM3`: CRT form `(p, q, dP, dQ, qInv)`
  - `caam_rsa_dec()` selects the descriptor form based on parsed private key material.
  - Submission goes through `caam_jr_enqueue()` directly or through `crypto_engine` if backlog is allowed.

- Dependencies:
  - Uses RSA parsers from the crypto API (`rsa_parse_pub_key`, `rsa_parse_priv_key`), CAAM JR transport, and descriptor/PDB helpers declared in `caampkc.h` and other CAAM headers.
  - `caam_pkc_init()` checks PKHA presence in hardware registers before registering algorithms.

- Risks:
  - Input normalization is delicate: leading zeros may be stripped, or missing bytes are supplied via `zero_buffer`; both affect the exact value sent to hardware.
  - Every request maps multiple key pieces and sometimes scratch buffers (`tmp1`, `tmp2`); cleanup correctness depends on key form.
  - Private-key parsing mutates available optimization level: successful CRT extraction upgrades from `FORM2` to `FORM3`.
  - Hard limit is 4096-bit modulus (`caam_rsa_check_key_length()`); larger keys are rejected.

- Study notes:
  - This is decrypt/encrypt oriented; there is no separate sign/verify API surface here.
  - Unlike the hash/symmetric paths, RSA descriptors are built fully per request because there is no shared-descriptor reuse model.

## `sources/bpf-next/drivers/crypto/caam/caampkc.h`
Purpose: Type definitions and descriptor-construction declarations for the CAAM RSA implementation.

- Important symbols:
  - `enum caam_priv_key_form` documents the three private-key layouts CAAM supports.
  - `struct caam_rsa_key` stores all parsed RSA components plus scratch buffers and lengths.
  - `struct caam_rsa_ctx` is the per-tfm state: parsed key, JR device, and padding DMA address.
  - `struct caam_rsa_req_ctx` stores the possibly fixed-up source SG, per-request edesc, and completion callback.
  - `struct rsa_edesc` is the request-owned buffer carrying SG metadata, PDB union, and job descriptor.

- Integration role:
  - Serves as the internal ABI between `caampkc.c` and RSA descriptor/PDB constructors (`init_rsa_pub_desc`, `init_rsa_priv_f{1,2,3}_desc`).

- Risks/study notes:
  - The comments make clear that `tmp1`/`tmp2` are hardware scratch state, not optional caches.
  - `rsa_edesc` uses a flexible-array `hw_desc[]`; callers must size allocation for descriptor words plus any SG table space exactly.
