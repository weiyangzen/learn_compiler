## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.c`
Purpose: debugfs-backed statistics collection for the Intel IAA crypto driver. It tracks global totals plus per-device and per-workqueue compression/decompression usage and a few completion error classes.

Important symbols/configuration:
- Global `atomic64_t` counters: `total_comp_calls`, `total_decomp_calls`, `total_sw_decomp_calls`, byte totals, and completion error counters.
- Update helpers such as `update_total_comp_calls()`, `update_wq_comp_bytes()`, `update_completion_timeout_errs()`.
- Reset/show helpers: `reset_iaa_crypto_stats()`, `reset_device_stats()`, `global_stats_show()`, `wq_stats_show()`.
- Debugfs entrypoints: `iaa_crypto_debugfs_init()`, `iaa_crypto_debugfs_cleanup()`, `wq_stats_reset_fops`.

Dependencies:
- Linux debugfs/seq_file infrastructure.
- IAA driver globals/types from `"iaa_crypto.h"` and `"iaa_crypto_stats.h"`, especially `iaa_devices`, `iaa_devices_lock`, `struct iaa_device`, `struct iaa_wq`.
- IDXD workqueue private-data access via `idxd_wq_get_private()`.

Integration role:
- This is instrumentation only; other IAA code calls the exported update helpers on request submission/completion paths.
- Debugfs exposes:
  - `iaa_crypto/global_stats`
  - `iaa_crypto/wq_stats`
  - `iaa_crypto/stats_reset`

Risks:
- File creation return values are ignored; partial debugfs setup is possible without explicit error reporting.
- Reset/show operations lock the device list but global atomic counters are reset without coordinating with concurrent updates, so snapshots/resets are best-effort.
- The code assumes `idxd_wq_get_private()` returns a valid `struct iaa_wq *`.

Study notes:
- Per-WQ updates also increment the parent device counters, so device totals are aggregations of WQ traffic.
- `stats_reset` ignores the written value; any write triggers reset.

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.h`
Purpose: public interface for optional IAA crypto statistics support.

Important symbols/configuration:
- Guarded by `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS`.
- Declares init/cleanup and all counter update helpers.
- When the config is disabled, every API becomes an inline no-op or returns success.

Dependencies:
- Uses `struct idxd_wq *` in prototypes.
- Intended to be included by IAA request-processing code.

Integration role:
- Lets the rest of the driver call stats hooks unconditionally without scattering `#ifdef`s.

Risks:
- Silent no-op stubs can hide missing stats support during testing if the config is off.

Study notes:
- The header is purely an abstraction layer; all real behavior lives in `iaa_crypto_stats.c`.

## `sources/bpf-next/drivers/crypto/intel/ixp4xx/Kconfig`
Purpose: Kconfig entry for the IXP4xx hardware crypto acceleration driver.

Important symbols/configuration:
- `CRYPTO_DEV_IXP4XX` is a `tristate`.
- Depends on `(ARCH_IXP4XX || COMPILE_TEST) && IXP4XX_QMGR && IXP4XX_NPE`.
- Selects AES/DES block modes, AEAD/authenc, and skcipher support.

Dependencies:
- Platform queue manager and NPE support are mandatory.
- Pulls in Crypto API building blocks via `select`.

Integration role:
- Enables compilation/registration of the `ixp4xx_crypto` module.

Risks:
- `select` forces crypto primitives in; dependency issues are handled centrally here rather than in code.

Study notes:
- The help text makes this driver clearly NPE-engine-specific.

## `sources/bpf-next/drivers/crypto/intel/ixp4xx/Makefile`
Purpose: build rule for the IXP4xx crypto driver.

Important symbols/configuration:
- `obj-$(CONFIG_CRYPTO_DEV_IXP4XX) += ixp4xx_crypto.o`

Dependencies:
- Tied directly to the Kconfig symbol above.

Integration role:
- Produces a single module/object from `ixp4xx_crypto.c`.

Risks:
- None visible; standard one-line kernel build glue.

Study notes:
- No split objects here; all logic is concentrated in one source file.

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

## `sources/bpf-next/drivers/crypto/intel/keembay/Kconfig`
Purpose: Kconfig for Intel Keem Bay OCS crypto blocks: AES/SM4, ECC, and HCU hashing.

Important symbols/configuration:
- `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4`: main AES/SM4 accelerator, selects `CRYPTO_SKCIPHER`, `CRYPTO_AEAD`, `CRYPTO_ENGINE`.
- Optional mode toggles:
  - `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4_ECB`
  - `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4_CTS`
- `CRYPTO_DEV_KEEMBAY_OCS_ECC`: ECDH-256/ECDH-384 accelerator.
- `CRYPTO_DEV_KEEMBAY_OCS_HCU`: hash/HMAC accelerator.
- Optional `CRYPTO_DEV_KEEMBAY_OCS_HCU_HMAC_SHA224`.

Dependencies:
- Mostly `ARCH_KEEMBAY || COMPILE_TEST`, `HAS_IOMEM`, and `OF`.
- All runtime drivers are crypto-engine based.

Integration role:
- Controls which source objects and algorithm families are built and exposed.

Risks:
- Optional ECB/CTS support is deliberately separated because the help text discourages their use.

Study notes:
- The Kconfig is explicit about algorithm coverage and security caveats.

## `sources/bpf-next/drivers/crypto/intel/keembay/Makefile`
Purpose: build rules for Keem Bay OCS crypto drivers.

Important symbols/configuration:
- AES/SM4 module: `keembay-ocs-aes-objs := keembay-ocs-aes-core.o ocs-aes.o`
- ECC module: `keembay-ocs-ecc.o`
- HCU module: `keembay-ocs-hcu-objs := keembay-ocs-hcu-core.o ocs-hcu.o`

Dependencies:
- Mirrors the Kconfig symbols.

Integration role:
- Splits each subsystem into a Crypto API “core” file plus lower-level MMIO/DMA helper file where applicable.

Risks:
- None visible.

Study notes:
- AES and HCU are intentionally layered into core + hardware backend.

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-aes-core.c`
Purpose: Crypto API front-end for Keem Bay OCS AES/SM4 acceleration, built on `crypto_engine` and the low-level `ocs-aes.*` helpers.

Important symbols/configuration:
- Transform context: `struct ocs_aes_tctx`
  - stores key, selected cipher, bound device, fallback tfm, `use_fallback`.
- Request context: `struct ocs_aes_rctx`
  - tracks mode/instruction, SG/DMA bookkeeping, DLL descriptors, CTS/CBC/GCM/CCM state.
- Key paths:
  - `check_key()`, `save_key()`
  - `kmb_ocs_sk_set_key()`, `kmb_ocs_aead_set_key()`
- Request admission:
  - `kmb_ocs_sk_common()`
  - `kmb_ocs_aead_common()`
- DMA prep and execution:
  - `kmb_ocs_sk_prepare_inplace()`, `_notinplace()`, `kmb_ocs_sk_run()`
  - `kmb_ocs_aead_dma_prepare()`, `kmb_ocs_aead_run()`
- Engine callbacks:
  - `kmb_ocs_aes_sk_do_one_request()`
  - `kmb_ocs_aes_aead_do_one_request()`
- Algorithm tables:
  - `algs[]` for skcipher
  - `algs_aead[]` for GCM/CCM AEAD

Dependencies:
- Crypto API (`skcipher`, `aead`, `crypto_engine`).
- Low-level MMIO/DMA helpers from `"ocs-aes.h"`: `ocs_aes_set_key()`, `ocs_aes_op()`, `ocs_aes_gcm_op()`, `ocs_aes_ccm_op()`, `ocs_create_linked_list_from_sg()`, `ocs_aes_bypass_op()`.
- SG utilities and DMA mapping APIs.
- Platform device / OF / IRQ setup.

Integration role:
- Registers Keem Bay driver names such as `cbc-aes-keembay-ocs`, `gcm-sm4-keembay-ocs`, optional ECB/CTS variants.
- Uses software fallback only for AES-192, because the hardware key validation path only accepts AES-128/AES-256 or SM4-128.
- Queues async work through one hardware device stored in a global list.

Risks:
- Fallback AEAD path reuses `aead_request_ctx(req)` as a subrequest buffer; correctness depends on the request-size calculation in `ocs_aes_aead_cra_init()`.
- `kmb_ocs_aead_dma_prepare()` uses `ocs_aes_bypass_op()` to copy AAD in not-in-place cases; this couples correctness to the AES bypass engine.
- Comment text around key sizes says “128-byte/256-byte” for AES and SM4, but the code clearly uses byte counts representing 128/192/256-bit keys.
- `kmb_ocs_aes_find_dev()` assumes at least one device is present when list lookup happens.

Study notes:
- The skcipher path normalizes CTS semantics: OCS uses CBC-CS2, but the driver swaps blocks to match Crypto API expectations of CBC-CS3-style behavior.
- GCM encrypt appends the tag in software after DMA cleanup; CCM encrypt relies on hardware layout behavior.

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-ecc.c`
Purpose: Keem Bay OCS ECC Crypto API driver for ECDH over NIST P-256 and P-384 using `crypto_engine`.

Important symbols/configuration:
- Device context: `struct ocs_ecc_dev`
- Transform context: `struct ocs_ecc_ctx` with selected curve and private key.
- MMIO instruction constants: `OCS_ECC_INST_*`, register offsets, op-size selectors.
- Core operations:
  - `kmb_ecc_point_mult()` for scalar-point multiplication in hardware.
  - `kmb_ecc_do_scalar_op()` for modular mul/add/pow helpers.
- Key validation/generation:
  - `kmb_ecc_is_key_valid()`
  - `kmb_ecc_gen_privkey()`
  - `kmb_ocs_ecc_is_pubkey_valid_partial()` / `_full()`
- Crypto API hooks:
  - `kmb_ocs_ecdh_set_secret()`
  - `kmb_ocs_ecdh_generate_public_key()`
  - `kmb_ocs_ecdh_compute_shared_secret()`

Dependencies:
- Kernel ECC helpers (`ecc_curve`, `ecc_point`, `vli_*`, `ecc_swap_digits`).
- `crypto_ecdh_decode_key()`, `crypto_stdrng_get_bytes()`, `crypto_engine`.
- Platform IRQ/MMIO and OF matching.

Integration role:
- Registers two KPP algorithms:
  - `ecdh-nist-p256-keembay-ocs`
  - `ecdh-nist-p384-keembay-ocs`
- Offloads point multiplication but still uses software-side validation and key marshaling.

Risks:
- `kmb_ocs_ecc_find_dev()` uses `list_first_entry()` without an empty-list check under the lock; it assumes probe has already populated the global device list.
- Shared-secret output truncates to `req->dst_len` if shorter than the coordinate size; that matches the code’s behavior but callers must size buffers correctly.
- Public-key validation uses multiple hardware scalar ops, so failure handling and zeroization matter for robustness.

Study notes:
- The driver implements stronger verification than simple on-curve checks: generated public keys go through full SP800-56A validation including `nQ == infinity`.
- Private keys are stored byte-swapped into internal digit format with `ecc_swap_digits()`.

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-hcu-core.c`
Purpose: Crypto API `ahash`/HMAC front-end for the Keem Bay OCS Hash Control Unit, including streaming hash state handling and mixed HW/SW HMAC support.

Important symbols/configuration:
- Transform context: `struct ocs_hcu_ctx`
  - bound device, optional HMAC key, SM3/HMAC flags.
- Request context: `struct ocs_hcu_rctx`
  - algorithm metadata, buffer, DMA list, incremental hash context, SG progress tracking, HMAC mode flags.
- Request flags:
  - `REQ_FINAL`
  - `REQ_FLAGS_HMAC`
  - `REQ_FLAGS_HMAC_HW`
  - `REQ_FLAGS_HMAC_SW`
- Data-flow helpers:
  - `flush_sg_to_ocs_buffer()`
  - `kmb_ocs_dma_prepare()`
  - `kmb_ocs_hcu_dma_cleanup()`
- HMAC handling:
  - `prepare_ipad()`
  - `kmb_ocs_hcu_setkey()`
  - final OPAD software completion in `kmb_ocs_hcu_do_one_request()`
- Crypto API hooks:
  - `kmb_ocs_hcu_init/update/final/finup/digest/export/import`

Dependencies:
- Crypto engine and ahash internals.
- Low-level backend from `"ocs-hcu.h"`: DMA-list management, hash update/final/digest/HMAC operations.
- SHA2/SM3 constants and HMAC pad constants.
- DMA mapping and scatterwalk utilities.

Integration role:
- Registers async hashes and HMACs for SHA-224 (optional), SHA-256, SHA-384, SHA-512, and SM3.
- Chooses between pure hardware HMAC and software-assisted HMAC:
  - HW HMAC only when the request is final-only, non-empty, and key length fits the hardware limit.
  - Otherwise it hashes `k ^ ipad || m` incrementally and finishes with software-computed `k ^ opad || inner_digest`.

Risks:
- SW/HW HMAC mode switches are stateful per request; mixed update/final sequencing is subtle.
- `kmb_ocs_hcu_setkey()` hashes oversized HMAC keys by instantiating another ahash tfm by driver name; that creates a recursive dependency on the same driver registration set.
- Buffer sizing assumes `2 * SHA512_BLOCK_SIZE` is enough for the largest pad+partial/digest combination, which is true for visible algorithms.
- Error path in `kmb_ocs_hcu_do_one_request()` returns `rc` without calling `crypto_finalize_hash_request()`.

Study notes:
- Incremental requests keep partial trailing bytes in `rctx->buffer`; only block-aligned portions are sent to hardware until finalization.
- `export`/`import` simply memcpy the whole request context, including SG traversal state.

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.c`
Purpose: low-level MMIO/DMA backend for Keem Bay OCS AES/SM4, implementing raw block/AEAD operations and SG-to-hardware DMA linked-list creation.

Important symbols/configuration:
- Register offsets for AES core and DMA engine.
- DMA/AES control bits such as `AES_A_DMA_DMA_MODE_*`, `AES_ACTIVE_*`, `AES_COMPLETE_INT`.
- Linked-list descriptor: `struct ocs_dma_linked_list`.
- Public operations:
  - `ocs_aes_set_key()`
  - `ocs_aes_op()`
  - `ocs_aes_gcm_op()`
  - `ocs_aes_ccm_op()`
  - `ocs_create_linked_list_from_sg()`
  - `ocs_aes_irq_handler()`
- GCM helpers:
  - `ocs_aes_gcm_write_j0()`
  - `ocs_aes_gcm_read_tag()`
- CCM helpers:
  - `ocs_aes_ccm_write_b0()`
  - `ocs_aes_ccm_write_adata_len()`
  - `ocs_aes_ccm_do_adata()`
  - `ccm_compare_tag_to_yr()`

Dependencies:
- MMIO accessors, DMA APIs, SG DMA metadata.
- Constants from Crypto API headers (`AES_BLOCK_SIZE`, `GCM_AES_IV_SIZE`).
- Device context/type definitions in `"ocs-aes.h"`.

Integration role:
- Encapsulates the device-specific sequencing that higher layers call after they have mapped SGs and built OCS DLLs.
- Also provides a DMA-only bypass mode used by the core driver for copying.

Risks:
- This layer is timing-sensitive for CCM decrypt and busy-waits on performance counters / status bits.
- `ocs_create_linked_list_from_sg()` assumes the caller already DMA-mapped SG entries and uses `sg_dma_len/address` directly.
- `ocs_aes_validate_inputs()` is strict and returns `-EINVAL` on many shape mismatches; higher layers must normalize requests first.
- IRQ handling treats any DMA error bit as generic `-EIO` via `dma_err_mask`, losing detail.

Study notes:
- GCM uses register-based tag extraction; CCM decrypt feeds the encrypted tag back through the input FIFO and compares hardware-generated values.
- Endianness programming is centralized in `aes_a_set_endianness()` with a fixed literal `0x7FF`.

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.h`
Purpose: shared declarations for the Keem Bay OCS AES/SM4 core and backend files.

Important symbols/configuration:
- Enums:
  - `enum ocs_cipher`
  - `enum ocs_mode`
  - `enum ocs_instruction`
- Device context: `struct ocs_aes_dev`
- DMA linked-list descriptor wrapper: `struct ocs_dll_desc`
- APIs for key setup, basic cipher op, GCM/CCM ops, DLL creation, IRQ handler.
- Inline `ocs_aes_bypass_op()` helper.

Dependencies:
- DMA mapping types, `struct crypto_engine`, completion, IRQ return types.

Integration role:
- Forms the internal ABI between `keembay-ocs-aes-core.c` and `ocs-aes.c`.

Risks:
- The bypass helper hardcodes `OCS_MODE_ECB`/`OCS_AES` with `OCS_BYPASS`; this is intentional but non-obvious without the backend semantics.

Study notes:
- `struct ocs_aes_dev` exposes only the shared state needed across layers: MMIO base, IRQ completion/error state, and crypto engine.

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.c`
Purpose: low-level HCU backend implementing MMIO configuration, DMA linked-list handling, hash state save/restore, digest computation, and hardware HMAC.

Important symbols/configuration:
- MMIO register offsets for HCU core and DMA block.
- Internal DMA list representation:
  - `struct ocs_hcu_dma_entry`
  - `struct ocs_hcu_dma_list`
- Core backend APIs:
  - `ocs_hcu_dma_list_alloc/free/add_tail()`
  - `ocs_hcu_hash_init/update/finup/final()`
  - `ocs_hcu_digest()`
  - `ocs_hcu_hmac()`
  - `ocs_hcu_irq_handler()`
- Hardware helpers:
  - `ocs_hcu_hw_cfg()`
  - `ocs_hcu_write_key()`, `ocs_hcu_clear_key()`
  - `ocs_hcu_ll_dma_start()`
  - `ocs_hcu_get/set_intermediate_data()`

Dependencies:
- HCU public types from `"ocs-hcu.h"`.
- DMA coherent allocation, DMA mapping, completions, polling utilities.
- SHA digest-size constants.

Integration role:
- Provides the device-primitive layer consumed by `keembay-ocs-hcu-core.c`.
- Supports both streaming hash continuation via intermediate chain/msg-length state and one-shot digest/HMAC.

Risks:
- `ocs_hcu_digest()` returns early on IRQ wait failure without unmapping the DMA buffer, so the failure path appears to leak a DMA mapping.
- DMA list entries store addresses in `u32`; the header enforces a 32-bit DMA mask, so callers must preserve that invariant.
- HMAC key programming writes reversed word order plus byte-swap config; correctness depends on the documented hardware endianness contract.

Study notes:
- Non-final hash updates use DMA completion IRQ, not HCU_DONE IRQ, because the engine does not signal completion until termination.
- Intermediate state includes both chaining value and bit-length counters, mirroring Merkle-Damgard continuation state.

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.h`
Purpose: shared declarations for the Keem Bay HCU core and backend.

Important symbols/configuration:
- `OCS_HCU_DMA_BIT_MASK` and `OCS_HCU_HW_KEY_LEN`.
- `enum ocs_hcu_algo` values used directly in hardware mode programming.
- Shared structs:
  - `struct ocs_hcu_dev`
  - `struct ocs_hcu_idata`
  - `struct ocs_hcu_hash_ctx`
- Prototypes for IRQ handling, DMA-list APIs, hash/HMAC APIs.

Dependencies:
- DMA API types and SHA-512 digest size constant.

Integration role:
- Defines the internal contract between the Crypto API layer and the MMIO backend.

Risks:
- `struct ocs_hcu_idata.digest` is always `SHA512_DIGEST_SIZE`, so smaller algorithms carry oversized buffers by design.

Study notes:
- The header is intentionally backend-oriented, not a public UAPI surface.

## `sources/bpf-next/drivers/crypto/intel/qat/Kconfig`
Purpose: top-level Kconfig for Intel QAT devices and their per-SKU/per-VF variants.

Important symbols/configuration:
- Base hidden `CRYPTO_DEV_QAT` selects broad crypto/compression dependencies.
- Device-specific toggles:
  - PFs: `CRYPTO_DEV_QAT_DH895xCC`, `C3XXX`, `C62X`, `4XXX`, `420XX`, `6XXX`
  - VFs: `DH895xCCVF`, `C3XXXVF`, `C62XVF`
- Optional `CRYPTO_DEV_QAT_ERROR_INJECTION` under `DEBUG_FS`.

Dependencies:
- Mostly `PCI`; some are disallowed on big-endian except `COMPILE_TEST`.
- Base symbol selects symmetric, asymmetric, compression, firmware loader, and CRC8 support.

Integration role:
- Gates the common QAT tree and specific device subdirectories.

Risks:
- The base symbol is non-prompted and is only enabled transitively via concrete device options.

Study notes:
- Compression and crypto are treated as a combined capability surface throughout the config.

## `sources/bpf-next/drivers/crypto/intel/qat/Makefile`
Purpose: top-level build rules for the QAT driver family.

Important symbols/configuration:
- Adds `-I$(src)/qat_common` to all subdir compilation.
- Builds `qat_common/` for base support and per-device directories for each enabled SKU/VF.

Dependencies:
- Controlled by the Kconfig symbols in the parent file.

Integration role:
- Assembles the multi-directory QAT driver tree.

Risks:
- Include-path injection means subdirectories rely on shared headers from `qat_common`.

Study notes:
- `CONFIG_CRYPTO_DEV_QAT` alone only brings in `qat_common`; actual hardware support comes from the per-device symbols.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/Makefile`
Purpose: build rule for the QAT 420xx device driver.

Important symbols/configuration:
- `qat_420xx-y := adf_drv.o adf_420xx_hw_data.o`

Dependencies:
- Enabled by `CONFIG_CRYPTO_DEV_QAT_420XX`.

Integration role:
- Combines generic driver glue (`adf_drv.o`) with the 420xx hardware-description file in this prompt.

Risks:
- None visible in this file.

Study notes:
- The hardware-data file is the device-specific configuration source in this subset.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.c`
Purpose: device-specific hardware description and service/firmware mapping for Intel QAT 420xx.

Important symbols/configuration:
- Firmware object tables:
  - `adf_420xx_fw_objs[]`
  - service-specific configs like `adf_fw_cy_config`, `adf_fw_dc_config`, `adf_fw_dcc_config`
- AE group masks: `ADF_AE_GROUP_0..4`
- Capability construction:
  - `get_ae_mask()`
  - `update_ae_mask()`
  - `get_accel_cap()`
- Firmware/UOF selection helpers:
  - `uof_get_num_objs()`
  - `get_fw_config()`
  - `uof_get_name_420xx()`
  - `uof_get_obj_type()`
  - `uof_get_ae_mask()`
  - `get_ena_thd_mask()`
- Hardware-data initializer:
  - `adf_init_hw_data_420xx()`
  - `adf_clean_hw_data_420xx()`

Dependencies:
- QAT common headers/APIs: admin, bank state, config services, Gen4 config/CSR/PFVF/PM/RAS/TL/VF migration, timers.
- PCI config-space reads for capability fuse bits.
- Service selection via `adf_get_service_enabled(accel_dev)`.

Integration role:
- Fills an `adf_hw_device_data` vtable/descriptor with Gen4/420xx-specific values: ring topology, firmware names, interrupt handlers, admin comms, PM, reset, rate limiting, telemetry, error masks, and capability masks.
- Determines which firmware objects get loaded onto which accelerator-engine groups depending on the configured service mix.

Risks:
- Many switch statements default to zero/NULL on unknown service selections; callers must handle unsupported service modes carefully.
- `get_accel_cap()` mutates `ae_mask` as a side effect through `update_ae_mask()`, so capability queries are not purely observational.
- `get_rp_group()` special-cases `ADF_AE_GROUP_2` depending on whether the active firmware config pointer equals `adf_fw_cy_config`.

Study notes:
- Capability masking is two-stage:
  1. fuse bits disable slices/features,
  2. selected service configuration limits which AEs are actually used.
- DCC mode retains some symmetric capabilities only for chaining, then explicitly removes `ICP_ACCEL_CAPABILITIES_CRYPTO_SYMMETRIC`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.h`
Purpose: constants and prototypes for QAT 420xx hardware-data initialization.

Important symbols/configuration:
- Engine counts/masks:
  - `ADF_420XX_MAX_ACCELENGINES`
  - `ADF_420XX_ACCELENGINES_MASK`
  - `ADF_420XX_ADMIN_AE_MASK`
- Error/parity masks for Gen4 RAS setup.
- Firmware file names:
  - `ADF_420XX_FW`, `ADF_420XX_MMP`, `ADF_420XX_SYM_OBJ`, `...`
- Rate-limiting constants and AE clock frequency `ADF_420XX_AE_FREQ`.
- Prototypes:
  - `adf_init_hw_data_420xx()`
  - `adf_clean_hw_data_420xx()`

Dependencies:
- `adf_accel_devices.h` for `struct adf_hw_device_data`.

Integration role:
- Centralizes 420xx-specific constants used by the implementation file and likely by adjacent QAT Gen4 code.

Risks:
- Constants encode ABI-like expectations for firmware naming and hardware topology; mismatches would break probe/runtime setup.

Study notes:
- `ADF_420XX_SSMFEATREN_MASK` documents exactly which parity/logging bits the driver enables.
