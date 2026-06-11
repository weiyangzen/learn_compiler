## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.c`
Purpose: core Linux crypto API binding for HiSilicon SEC v2/v3 symmetric crypto. It implements `skcipher` and `aead` offload, request/DMA lifecycle, hardware descriptor fill, completion handling, fallback to software, and algorithm registration.

Important symbols/configuration: `sec_ctx` is the per-TFM state anchor; `sec_req_op` virtualizes request flow for BD type2 vs type3; `sec_skciphers[]` and `sec_aeads[]` are the exported algorithm tables gated by hardware bitmap. Large macro blocks define descriptor bitfields, pbuf layout, IV/MAC sizing, and retry/backlog policy.

Dependencies: kernel crypto core (`skcipher`, `aead`, authenc helpers, fallback TFMs), DMA APIs, `idr`, HiSilicon QM/QP services (`hisi_qp_send`, queue callbacks, SGL pool helpers), and descriptor/layout definitions from `sec_crypto.h` plus driver-private types from `sec.h`.

Integration role: this is the operational layer beneath `sec_main.c`. `sec_main.c` creates devices/QPs and calls `sec_register_to_crypto()`, while this file allocates per-request queue resources, maps scatterlists into SEC-specific SGL/pbuf form, fills `sec_sqe`/`sec_sqe3`, sends to hardware, and completes crypto requests.

Risks: correctness depends on many version- and mode-specific branches, especially BD2 vs BD3, AEAD CBC/CCM/GCM IV handling, and pbuf vs SGL mapping. Fallback behavior is broad and sometimes policy-driven rather than strictly error-driven, so tracing whether a request really hit hardware requires following `need_fallback`, `req_id < 0`, and `ctx->qps`. Queue/backlog and DMA cleanup paths are subtle and worth auditing for resource leaks on partial failure.

Study notes: start from `sec_skcipher_crypto()` / `sec_aead_crypto()`, then trace `ctx->req_op->process -> sec_process -> sec_request_transfer -> bd_fill -> sec_bd_send -> sec_req_cb/sec_req_cb3`. For AEAD, separately study `sec_aead_set_iv()`, `sec_auth_bd_fill_*()`, and `sec_aead_callback()` because authentication tag placement and IV updates are mode-specific.

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.h`
Purpose: SEC hardware ABI header. It defines cipher/auth enums, descriptor type identifiers, status parsing structure, and the packed BD type2/type3 submission/completion layouts consumed by `sec_crypto.c`.

Important symbols/configuration: `SEC_AIV_SIZE`, `SEC_IV_SIZE`, `SEC_MAX_KEY_SIZE`, algorithm enums (`sec_calg`, `sec_hash_alg`, `sec_cmode`), and the descriptor structs `sec_sqe_type2`, `sec_sqe`, `sec_sqe3`. Bitfield comments are the main documentation for descriptor encoding.

Dependencies: Linux integer/endian types and `struct hisi_qm` for registration prototypes. The rest of the data model depends on private definitions in `sec.h`.

Integration role: `sec_crypto.c` writes these structures directly before queue submission, and completion callbacks decode `done_flag`, `tag`, and `error_type` through this ABI. Any hardware-version split in the C file is anchored here.

Risks: descriptor structs are layout-sensitive and effectively part of the device ABI. Changes must preserve packing/alignment and bit positions exactly. Several enums overlap numerically in hardware-specific ways, so misuse across modes can silently program the wrong operation.

Study notes: read this alongside `sec_skcipher_bd_fill*()` and `sec_aead_bd_fill*()` in `sec_crypto.c`; that is where each field becomes concrete. The comments on `done_flag`, `auth_mac_key`, and address-type fields are especially important for debugging completions.

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_main.c`
Purpose: PCI/QM driver for the HiSilicon SEC accelerator. It handles probe/remove, PF/VF configuration, capability discovery, SVA/IOMMU tuning, debugfs exposure, hardware init, and RAS/error handling.

Important symbols/configuration: module params `pf_q_num`, `ctx_q_num`, `vfs_num`, `uacce_mode`; capability tables `sec_basic_info[]` and `sec_cap_query_info[]`; `sec_devices` list hooks into generic QM crypto registration; `sec_err_ini` supplies SEC-specific reset/error callbacks to the common QM layer.

Dependencies: PCI, PM runtime, debugfs, IOMMU, UACCE, and the generic HiSilicon QM framework. It also depends on `sec_register_to_crypto()` / `sec_unregister_from_crypto()` from `sec_crypto.c`.

Integration role: this is the device-management half of SEC. It creates and starts the QM, stores capability registers, publishes algorithm bitmaps, sets controller/global state, and delegates actual crypto request handling to `sec_crypto.c`.

Risks: hardware-version branches are extensive (`QM_HW_V1/V2/V3`), especially for SVA registers, clock gating, and error masks. Capability tables drive most policy; a bad table entry can misconfigure queues or advertise unsupported algorithms. Debugfs and reset/error code touch many registers directly and should be treated as hardware-contract code.

Study notes: the probe path is `sec_probe -> sec_qm_init -> sec_probe_init -> hisi_qm_start -> sec_debugfs_init -> hisi_qm_alg_register`. For failure/recovery behavior, trace `sec_err_info_init`, `sec_hw_error_enable`, and `sec_get_err_result`.

## `sources/bpf-next/drivers/crypto/hisilicon/sgl.c`
Purpose: shared helper layer for allocating, populating, and clearing HiSilicon hardware scatter-gather lists used by SEC/ZIP offload paths.

Important symbols/configuration: `struct hisi_acc_hw_sgl` is the DMA-visible chain format; `struct hisi_acc_sgl_pool` owns preallocated coherent blocks; exported APIs are `hisi_acc_create_sgl_pool()`, `hisi_acc_free_sgl_pool()`, `hisi_acc_sg_buf_map_to_hw_sgl()`, and `hisi_acc_sg_buf_unmap()`.

Dependencies: DMA mapping, scatterlist helpers, and the common QM/accelerator headers. The pool sizing math depends on `MAX_PAGE_ORDER`, `PAGE_SHIFT`, and the fixed alignment constant `HISI_ACC_SGL_ALIGN_SIZE`.

Integration role: SEC and ZIP use this file to convert Linux SG lists into device-specific SGL memory without rebuilding allocation logic per driver. It is a reusable transport primitive rather than an algorithm implementation.

Risks: this implementation only supports a single hardware SGL object per mapping and enforces a hard `sge_nr` ceiling from pool configuration. Pool block count is capped at `HISI_ACC_MEM_BLOCK_NR`, so large queue-depth or large-SGE configurations can fail at init time. Because `page_ctrl` stores `sg_virt(sgl)`, assumptions about scatterlist backing memory matter for debugging.

Study notes: focus on `hisi_acc_sg_buf_map_to_hw_sgl()` and the pool allocator. When reading SEC/ZIP request code, remember that their `req_id` indexes directly into this preallocated pool.

## `sources/bpf-next/drivers/crypto/hisilicon/trng/Makefile`
Purpose: build glue for the HiSilicon TRNG v2 driver.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_TRNG) += hisi-trng-v2.o` and `hisi-trng-v2-objs = trng.o` mean the feature is a single-object platform driver controlled entirely by `CONFIG_CRYPTO_DEV_HISI_TRNG`.

Dependencies: Kbuild only.

Integration role: turns `trng.c` into the module/built-in object exported under the `hisi-trng-v2` name.

Risks: none in logic here; it is purely build wiring.

Study notes: useful mainly to confirm there are no split implementation files or test objects for this driver.

## `sources/bpf-next/drivers/crypto/hisilicon/trng/trng.c`
Purpose: platform driver for HiSilicon TRNG hardware, exposing both `hwrng` and, on newer hardware, a crypto RNG (`stdrng`) backed by a software DRBG seeded from the hardware TRNG block.

Important symbols/configuration: `struct hisi_trng` holds MMIO base, version, DRBG state, and list membership; `hisi_trng_alg` registers the crypto RNG; `hisi_trng_read()` services raw hwrng reads; `hisi_trng_set_seed()`, `hisi_trng_reseed()`, `hisi_trng_get_bytes()`, and `hisi_trng_generate()` implement the DRBG path. `HISI_TRNG_VER_V1` disables crypto RNG registration for v1.

Dependencies: platform bus, ACPI matching, `hwrng`, crypto RNG core, MMIO polling helpers, and a global device list protected by `trng_devices.lock`.

Integration role: unlike SEC/ZIP, this is not QM-based. It provides entropy directly to the kernel hwrng framework and optionally to the crypto API as `"stdrng"`.

Risks: the remove path busy-waits in `while (hisi_trng_del_from_list(trng)) ;`, so lingering users can spin CPU. Device selection for crypto contexts is simple least-`ctx_num` balancing across a global list. DRBG reseeding policy is based on `random_bytes` accounting and hardware reads, so failures in raw TRNG reads propagate into generate requests.

Study notes: separate the two service surfaces. `hisi_trng_read()` is raw hardware entropy; `hisi_trng_generate()` is DRBG output with reseed logic. Probe registers both when supported, but the crypto RNG is reference-counted globally with `trng_active_devs`.

## `sources/bpf-next/drivers/crypto/hisilicon/zip/Makefile`
Purpose: build glue for the HiSilicon ZIP accelerator driver stack.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_ZIP) += hisi_zip.o` and `hisi_zip-objs = zip_main.o zip_crypto.o dae_main.o` show the module is composed of PCI/QM control, crypto bindings, and optional DAE support.

Dependencies: Kbuild only.

Integration role: confirms `dae_main.c` is linked into the ZIP module, not a separate module.

Risks: none in logic here.

Study notes: use this to understand file ownership: `zip_main.c` is device management, `zip_crypto.c` is crypto API offload, `dae_main.c` is auxiliary engine support.

## `sources/bpf-next/drivers/crypto/hisilicon/zip/dae_main.c`
Purpose: support code for the ZIP-associated DAE block: memory init, UACCE algorithm exposure, and DAE-specific hardware error handling and OOO/AXI control.

Important symbols/configuration: `dae_is_support()` gates everything on `QM_SUPPORT_DAE`; `hisi_dae_set_user_domain()` initializes DAE memory; `hisi_dae_set_alg()` appends DAE algorithm names to the UACCE-visible string; `hisi_dae_hw_error_enable()/disable()` and `hisi_dae_get_err_result()` integrate DAE faults into the common reset flow.

Dependencies: MMIO, `struct hisi_qm`, UACCE-visible algorithm string storage, and error-recovery enums shared with the QM framework.

Integration role: `zip_main.c` delegates DAE initialization and error handling here, so ZIP presents a combined device view when DAE capability is present.

Risks: DAE is entirely feature-gated, so missing the capability bit silently disables this path. Error handling treats any NFE bit as reset-worthy. Algorithm-name concatenation is length-checked, but the shared `qm->uacce->algs` buffer is still a coupling point between subsystems.

Study notes: read this after `zip_main.c` to see how DAE hooks are inserted into the ZIP error-init structure. The `*_alg()` path matters only when UACCE mode is enabled.

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip.h`
Purpose: shared ZIP driver header defining SQE layout, device/DFX structs, capability enum values, and cross-file function prototypes.

Important symbols/configuration: `struct hisi_zip_sqe` is the compression/decompression descriptor ABI; `struct hisi_zip` embeds `struct hisi_qm`; `struct hisi_zip_dfx` defines per-device debug counters; `enum zip_cap_table_type` indexes capability tables consumed by `zip_main.c`.

Dependencies: list support and the generic HiSilicon QM header.

Integration role: `zip_crypto.c`, `zip_main.c`, and `dae_main.c` all depend on the SQE layout and shared device types declared here. It is the narrow ABI between control plane and request plane.

Risks: as with SEC descriptors, SQE field positions are hardware ABI. Many fields are unnamed `dwN` words, so correct interpretation depends entirely on macros in `zip_crypto.c`. Capability enum ordering must stay aligned with the capability tables in `zip_main.c`.

Study notes: pair this with the `HZIP_*` field masks in `zip_crypto.c`; the header alone gives layout, not semantics.

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip_crypto.c`
Purpose: Linux `acomp` binding for the HiSilicon ZIP hardware, currently exporting async `deflate` and `lz4` compression with fallback behavior.

Important symbols/configuration: `struct hisi_zip_ctx` owns two queue-pair contexts (`COMP` and `DECOMP`); `struct hisi_zip_req` tracks per-request SGL mappings and request ID; `hisi_zip_sqe_ops` abstracts SQE formatting; `hisi_zip_acomp_deflate` and `hisi_zip_acomp_lz4` are the registered algorithms. Runtime parameter `sgl_sge_nr` sizes the hardware SGL pool.

Dependencies: `acompress` crypto API, DMA mapping, scatterlists, the shared SGL helper layer in `sgl.c`, and the ZIP QM allocation helpers from `zip_main.c`.

Integration role: this is the request execution layer for the ZIP PCI driver. `zip_main.c` registers algorithms globally, while this file creates per-TFM QPs, builds SQEs, submits them, and completes requests through the async compression API.

Risks: decompression support is asymmetric: `deflate` uses hardware for both directions, but `lz4` decompression is forced to fallback (`hisi_zip_decompress`). The init path silently switches the context to software fallback on hardware/QP allocation failure, so registered algorithms may exist without actual offload. Queue-resource management is bitmap-based and bounded by SQ depth; `-EAGAIN` is the backpressure signal.

Study notes: trace `hisi_zip_acompress()` / `hisi_zip_adecompress()` into `hisi_zip_do_work()` and `hisi_zip_acomp_cb()`. The request lifetime is compact and easier to study than SEC’s, but SQE semantics rely on `dw7/dw9/dw26/dw27` masks.

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip_main.c`
Purpose: PCI/QM driver for the HiSilicon ZIP accelerator, including capability discovery, core/queue configuration, debugfs, reset/error handling, SVA/prefetch control, and registration of compression algorithms.

Important symbols/configuration: module params `perf_mode`, `uacce_mode`, `pf_q_num`, `vfs_num`; capability tables `zip_basic_cap_info[]` and `zip_cap_query_info[]`; `zip_devices` registers with the generic QM list; `hisi_zip_err_ini` injects ZIP- and DAE-specific reset/error callbacks. `zip_dev_algs[]` maps hardware capability bits to exposed UACCE algorithm strings.

Dependencies: PCI, PM, debugfs, UACCE, the common QM framework, and `dae_main.c` plus `zip_crypto.c` for the request/algorithm layers.

Integration role: this is the device-management anchor for ZIP. It brings up the controller, publishes capabilities, wires debugfs, and invokes `hisi_qm_alg_register()` so `zip_crypto.c` can expose `acomp` algorithms.

Risks: the file mixes ZIP and DAE error handling, SVA/prefetch, PF/VF setup, and debug plumbing, so reset sequencing is hardware-contract heavy. Some interrupt mask registers use inverse semantics (`~err_mask`), making audits error-prone. Capability-table shifts/masks are central to core enablement and algorithm advertisement.

Study notes: start from `hisi_zip_probe()`. For hardware setup, the key path is `hisi_zip_qm_init -> hisi_zip_set_user_domain_and_cache`. For recovery logic, read `hisi_zip_get_err_result()` together with the DAE helpers.

## `sources/bpf-next/drivers/crypto/img-hash.c`
Purpose: platform driver for an Imagination Technologies hash accelerator supporting one-shot MD5, SHA1, SHA224, and SHA256 via the async hash API, with DMA/CPU data feed paths and software fallback for streaming operations.

Important symbols/configuration: `struct img_hash_dev` owns device state, IRQ/tasklets, DMA channel, and crypto queue; `struct img_hash_request_ctx` stores per-request digest buffer, SG walk state, and embedded fallback request; `IMG_HASH_DMA_THRESHOLD` selects CPU vs DMA feed. `img_algs[]` registers four `ahash` algorithms.

Dependencies: clocks, DMAengine, scatterlists, IRQs, platform resources, and the kernel `ahash` API. Streaming callbacks (`update`, `final`, `finup`, `export`, `import`) use fallback ahash implementations such as `"sha256-lib"`.

Integration role: unlike SEC/ZIP, this driver is self-contained and platform-based. It registers algorithms directly on probe and processes queued `digest` requests through hardware.

Risks: only the `digest` path actually uses hardware; `init/update/final/...` all delegate to fallback state, so this is not a full hardware streaming hash implementation. DMA handling is complicated by the hardware’s lack of per-word valid-byte masking, requiring page-boundary alignment repair in `img_hash_dma_task()`. Tasklet/IRQ ordering and `hdev->flags` state transitions are the main concurrency surface.

Study notes: read `img_hash_digest()` and `img_hash_handle_queue()` first. Then study `img_hash_write_via_dma()` plus `img_hash_dma_task()` for the most hardware-specific logic. The fallback wiring in `img_hash_cra_init()` explains why streaming ops bypass hardware.

## `sources/bpf-next/drivers/crypto/inside-secure/Makefile`
Purpose: top-level build file for Inside Secure drivers in this subtree.

Important symbols/configuration: `crypto_safexcel-objs := safexcel.o safexcel_ring.o safexcel_cipher.o safexcel_hash.o` defines the Safexcel module composition, and `obj-y += eip93/` always descends into the `eip93` subdirectory.

Dependencies: Kbuild only.

Integration role: establishes that EIP93 is a separate nested build target alongside Safexcel, not folded into the same object.

Risks: none in logic here.

Study notes: useful for understanding subtree organization and which object files belong to the parent Safexcel driver versus the EIP93 child directory.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/Kconfig`
Purpose: Kconfig entry for enabling the EIP93 hardware crypto accelerator driver.

Important symbols/configuration: `config CRYPTO_DEV_EIP93` is a tristate gated by `SOC_MT7621 || ARCH_AIROHA || ECONET || COMPILE_TEST`. It selects core crypto library/config symbols for AES, DES, skcipher, AEAD, authenc, MD5, SHA1, and SHA256.

Dependencies: architecture/platform config plus the selected crypto framework pieces. No source-level runtime dependency details are present here.

Integration role: this is the configuration contract for the EIP93 driver set built by the local `Makefile`. The help text documents the supported algorithm families and modes exposed when the IP supports them.

Risks: support is conditional not just on config but on actual IP capabilities, so the help text is broader than any single SoC instance. The selects ensure software infrastructure is present, but not necessarily that every advertised offload mode exists in hardware.

Study notes: the help text is the only visible high-level behavior summary for EIP93 in this subset. It frames the likely scope of `eip93-cipher`, `eip93-aead`, and `eip93-hash` without exposing their code here.

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/Makefile`
Purpose: build glue for the EIP93 driver.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_EIP93) += crypto-hw-eip93.o`, with component list `eip93-main.o eip93-common.o eip93-cipher.o eip93-aead.o eip93-hash.o`.

Dependencies: Kbuild only.

Integration role: shows the EIP93 driver is split into control/common, cipher, AEAD, and hash implementation units, which matches the Kconfig help text.

Risks: none in logic here.

Study notes: useful for file discovery only; there are no tests or auxiliary build targets visible in this subset.
