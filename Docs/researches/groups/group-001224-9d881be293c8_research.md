## `sources/bpf-next/drivers/crypto/bcm/spu.c`
- Purpose: SPU-M message construction/parsing utilities for Broadcom crypto offload. `spum_dump_msg_hdr()` decodes big-endian MH/SCTX/BDESC/BD for debug; `spum_create_request()`, `spum_cipher_req_init()`, and `spum_cipher_req_finish()` build request headers for AEAD/hash/skcipher flows.
- Important symbols/dependencies: uses generic enums/param structs from [spu.h], SPU-M wire layout from [spum.h], and logging/helpers from [util.h]. Size/padding helpers include `spum_*_ctx_max_payload()`, `spum_hash_pad_len()`, `spum_gcm_ccm_pad_len()`, `spum_assoc_resp_len()`, `spum_digest_size()`, `spum_wordalign_padlen()`, and `spum_ccm_update_iv()`.
- Risks/study notes: header parsers trust layout and only sanity-check at end, so malformed buffers can overrun during debug parsing; SCTX sizing assumes key/IV lengths are word-aligned (`len / 4`); behavior is deliberately workaround-heavy for hardware quirks (`HASH_TYPE_FULL/FIN` avoided, XTS tweak forced into payload, AEAD IV length hardwired to 0).

## `sources/bpf-next/drivers/crypto/bcm/spu.h`
- Purpose: hardware-independent SPU API surface shared by SPU-M and SPU2. Defines generic cipher/hash/AEAD enums, request parameter structs, sizing constants, and function prototypes implemented by `spu.c`/`spu2.c`.
- Important symbols/configuration: `struct spu_request_opts`, `spu_cipher_parms`, `spu_hash_parms`, `spu_aead_parms`; inline helpers `spu_req_incl_icv()` and `spu_real_db_size()`; constants for padding/status/XTS/CCM formatting.
- Risks/study notes: several enum values intentionally alias each other (`HASH_MODE_NONE/HASH_MODE_HASH/HASH_MODE_XCBC`, `HASH_TYPE_*`, `CIPHER_TYPE_*`), so callers must interpret them in context rather than numerically.

## `sources/bpf-next/drivers/crypto/bcm/spu2.c`
- Purpose: SPU2-specific implementation of the same generic SPU API, centered on FMD/OMD header generation rather than SPU-M’s MH/SCTX/BDESC format. Includes translation from generic enums to SPU2 wire values and verbose header dump helpers.
- Important symbols/dependencies: `spu2_cipher_xlate()` / `spu2_hash_xlate()` map generic types into `spu2.h` enums; `spu2_fmd_ctrl{0,1,2,3}_write()` populate 64-bit control words; `spu2_create_request()` handles AEAD/skcipher request assembly, including special GCM/RFC4543 cases where payload-less GCM is converted into a hash-only path.
- Risks/study notes: mutates caller-owned parameter structs (`req_opts->auth_first`, `hash_parms->key_len`, `cipher_parms->key_len`, `cipher_parms->iv_len` in CCM update), so higher layers must not assume immutability; `spu2_cipher_req_finish()` ORs `data_size` into `ctrl3` without clearing prior payload bits, which looks fragile if a cached header is reused across varying request sizes.

## `sources/bpf-next/drivers/crypto/bcm/spu2.h`
- Purpose: SPU2 wire-format definitions: FMD struct, SPU2-specific cipher/hash enums, return-metadata modes, 64-bit field masks/shifts, payload/status constants, and exported SPU2 entry points.
- Important symbols/configuration: `struct SPU2_FMD` is the fixed metadata block; `SPU2_*` mask macros define the packed control-word ABI; `SPU2_MAX_PAYLOAD` derives from the 32-bit payload-length field.
- Risks/study notes: all control fields are little-endian `u64`, so callers must mask/shift after endian conversion; `SPU2_HEADER_ALLOC_LEN` uses `SPU_REQ_FIXED_LEN` instead of `SPU2_REQ_FIXED_LEN`, which appears to understate the fixed-header size if this macro is consumed elsewhere.

## `sources/bpf-next/drivers/crypto/bcm/spum.h`
- Purpose: SPU-M wire-format header definitions and constants used by `spu.c` to build/parse requests and responses.
- Important symbols/configuration: `struct BDESC_HEADER`, `BD_HEADER`, `MHEADER`, `SCTX`, `SPUHEADER`; flag/mask macros for MH, SCTX cipher/hash configuration, ICV/IV behavior, BD suppression, payload/status sizing, and response header sizes.
- Risks/study notes: structures are explicitly big-endian and bitfield macros are transport-format oriented, so host-order access must always go through `cpu_to_be*`/`be*_to_cpu`; `SPU_HEADER_ALLOC_LEN` is a cross-generation allocation bound and depends on external `MAX_KEY_SIZE`/`MAX_IV_SIZE`.

## `sources/bpf-next/drivers/crypto/bcm/util.c`
- Purpose: support code for the Broadcom SPU drivers: scatterlist slicing/copying, counter increment, synchronous software hashing fallback, debugfs stats export, and CCM integer formatting.
- Important symbols/dependencies: `spu_sg_at_offset()`, `spu_sg_count()`, `spu_msg_sg_add()`, `sg_copy_part_{to,from}_buf()`, `add_to_ctr()`, `do_shash()`, `spu_alg_name()`, `spu_setup_debugfs()`, `format_value_ccm()`; depends on Linux scatterlist, shash, debugfs, MMIO, and external Broadcom driver state (`bcm_device_private`, `iproc_priv`, counters in `cipher.h`).
- Risks/study notes: helpers return partial/zero results instead of hard-failing in some paths, so callers must validate lengths carefully; debugfs reporting reads live counters and MMIO state only for SPU-M; debug-only dump paths can sleep, which is useful for traceability but can distort timing badly.

## `sources/bpf-next/drivers/crypto/bcm/util.h`
- Purpose: public utility header for Broadcom SPU support functions plus debug logging macros.
- Important symbols/configuration: `flow_log`, `flow_dump`, `packet_log`, `packet_dump`, and `dump_sg` compile to printk/hex-dump code under `DEBUG` and to no-ops otherwise; exports scatterlist, hashing, debugfs, algorithm-name, and CCM-format helpers.
- Risks/study notes: debug macros may call `msleep()` when `debug_logging_sleep` is set, so enabling them changes execution behavior and would be unsafe to rely on in timing-sensitive/atomic contexts.

## `sources/bpf-next/drivers/crypto/caam/Kconfig`
- Purpose: build-time feature matrix for Freescale/NXP CAAM support, including the platform driver, job-ring backend, Crypto API registration, RNG/PKC helpers, and the DPAA2 CAAM variant.
- Important symbols/configuration: top-level `CRYPTO_DEV_FSL_CAAM`; nested `CRYPTO_DEV_FSL_CAAM_JR`; optional `CRYPTO_DEV_FSL_CAAM_CRYPTO_API`, `_CRYPTO_API_QI`, `_AHASH_API`, `_PKC_API`, `_RNG_API`, `_PRNG_API`, `_RNG_TEST`; ring sizing and interrupt-coalescing knobs; DPAA2 driver selects both crypto and hash descriptor support.
- Risks/study notes: defaults enable a broad feature set once CAAM is selected, expanding attack surface and binary size; Kconfig help explicitly warns that overly aggressive interrupt-coalescing thresholds can force timeouts.

## `sources/bpf-next/drivers/crypto/caam/Makefile`
- Purpose: object composition for CAAM drivers and feature-selected subcomponents.
- Important symbols/configuration: `-DDEBUG` is injected when `CONFIG_CRYPTO_DEV_FSL_CAAM_DEBUG=y`; `caam.o`, `caam_jr.o`, descriptor libraries, optional API backends, RNG/PKC/blob objects, optional `qi.o` and debugfs support, plus separate `dpaa2_caam.o`.
- Risks/study notes: module topology mirrors Kconfig closely, so research on runtime behavior should track which objects are conditionally linked; `ccflags-y += -DVERSION=\"\"` suggests version text is compiled in but intentionally blank here.

## `sources/bpf-next/drivers/crypto/caam/blob_gen.c`
- Purpose: CAAM blob encapsulation/decapsulation helper exported to other kernel users via `caam_process_blob()`, with init/exit helpers that borrow a job ring.
- Important symbols/dependencies: `CAAM_BLOB_DESC_BYTES_MAX` bounds descriptor allocation; `caam_blob_job_done()` bridges async JR completion into a stack `completion`; `check_caam_state()` inspects secure/trusted mode; `caam_process_blob()` builds a CAAM job descriptor with optional protected-key handling (`OP_PCL_BLOB_BLACK`, `OP_PCL_BLOB_EKT`) and DMA-maps input/output buffers.
- Risks/study notes: function is synchronous from the caller’s perspective and assumes the JR path reports normal work as `-EINPROGRESS`; it warns but still proceeds when hardware is not in secure/trusted mode, meaning blob generation may fall back to an insecure test key.

## `sources/bpf-next/drivers/crypto/caam/caamalg.c`
- Purpose: main CAAM Crypto API backend for skcipher and AEAD. It owns per-transform context setup, shared-descriptor generation, request DMA mapping, job descriptor emission, completion handling, fallback paths, and algorithm registration.
- Important symbols/dependencies: core state lives in `struct caam_ctx`; request-side state in `aead_edesc` and `skcipher_edesc`; descriptor builders are split across `*_set_sh_desc()`, `init_*_job()`, and `*_edesc_alloc()`; request submission uses `caam_jr_enqueue()` directly or `crypto_engine` backlog handling; registration tables `driver_algs[]` and `driver_aeads[]` enumerate exposed algorithms and quirks (`rfc3686`, `geniv`, `nodkp`).
- Integration role: `caam_init_common()` allocates/maps JR-backed DMA state per transform, `caam_algapi_init()` filters algorithm tables against hardware capability registers, and successful registrations appear in `/proc/crypto`; shared descriptors are reused across requests while per-request job descriptors carry packet-specific SG/IV metadata.
- Risks/study notes: visible code paths are highly DMA- and descriptor-size-sensitive, with many inline-vs-DMA key decisions based on hardware descriptor-buffer limits; several `setauthsize()` helpers ignore the return value of shared-descriptor rebuild functions, which can hide descriptor construction failures; XTS falls back to software for unsupported key splits/older eras, and protected-key/blob paths introduce extra DMA bookkeeping that deserves close follow-up in the unseen teardown/decrypt paths.
