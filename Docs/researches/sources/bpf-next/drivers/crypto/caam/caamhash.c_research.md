# Research: sources/bpf-next/drivers/crypto/caam/caamhash.c

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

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
