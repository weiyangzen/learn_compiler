## `sources/bpf-next/drivers/crypto/hisilicon/qm.c`
- Purpose: core HiSilicon QM (queue manager) driver for accelerator devices. It owns PCI/MMIO setup, queue-pair lifecycle, doorbells/mailboxes, EQ/AEQ/abnormal IRQs, UACCE exposure, SR-IOV VF queue partitioning, runtime PM, and PF/VF reset/error orchestration.
- Important symbols/configuration: large register map and bitfield macros define hardware ABI; `struct hisi_qm_hw_ops` abstracts HW version differences (`qm_hw_ops_v1`..`v4`); capability tables (`qm_cap_query_info`, `qm_cap_info_*`, `qm_basic_info`) drive version/cap probing; mailbox structs (`qm_mailbox`) and queue context structs (`qm_sqc/cqc/eqc/aeqc` via `qm_common.h`) are written directly to hardware.
- Main flow: `hisi_qm_init()` does PCI/resource/IRQ/memory/workqueue/UACCE setup; `hisi_qm_start()` programs VFT/EQ/AEQ/SQC/CQC and enables interrupts; `hisi_qm_create_qp()` / `hisi_qm_start_qp()` allocate and arm queue pairs; `hisi_qp_send()` writes SQEs and rings doorbells; IRQ handlers (`qm_eq_irq`, `qm_aeq_thread`, `qm_abnormal_irq`, `qm_mb_cmd_irq`) drive completions, fault handling, and PF/VF command traffic.
- Dependencies/integration: tightly coupled to `linux/hisi_acc_qm.h`, UACCE, PCI SR-IOV, runtime PM, ACPI reset methods, and per-accelerator error hooks in `qm->err_ini`. Higher-level accelerator drivers reuse exported helpers such as `hisi_qm_init/start/stop/uninit`, `hisi_qm_alloc_qps_node`, `hisi_qm_mb`, and reset/AER hooks.
- Risks: heavy concurrency across IRQs, workqueues, PM, resets, and PF/VF messaging; many state transitions depend on bits in `misc_ctl`/`status.flags`; mailbox implementation is ARM64-specific inline asm and returns zeroed data on other arches; queue invalidation/reset paths are subtle and can strand in-flight work; QoS/debugfs/reset share `QM_RESETTING`; hardware-version conditionals materially change behavior.
- Study notes: read this by lifecycle and plane: initialization/caps, queue programming, interrupt/completion path, PF/VF messaging, then reset/error recovery. The most ABI-sensitive pieces are the mailbox/doorbell formats, queue context packing, and VFT/shaper programming.

## `sources/bpf-next/drivers/crypto/hisilicon/qm_common.h`
- Purpose: shared QM hardware descriptor definitions used by the generic QM driver and accelerator-specific code.
- Important symbols: `struct qm_cqe`, `qm_eqe`, `qm_aeqe`, `qm_sqc`, `qm_cqc`, `qm_eqc`, `qm_aeqc` mirror device-visible layouts with little-endian fields; function declarations expose shared helpers `qm_set_and_get_xqc()`, `hisi_qm_show_last_dfx_regs()`, and `hisi_qm_set_algqos_init()`.
- Dependencies/integration: included by `qm.c` and likely device-specific drivers that need to fill/read QM queue context records.
- Risks: these structs are hardware ABI. Field order, width, and endianness must stay exact; any padding/alignment drift would break mailbox/XQC transactions. `QM_DBG_READ_LEN` is also defined in `qm.c`, so duplication can drift.
- Study notes: use this header as the reference for queue-context binary layouts while reading mailbox/XQC programming in `qm.c`.

## `sources/bpf-next/drivers/crypto/hisilicon/sec/Makefile`
- Purpose: Kbuild glue for the first-generation HiSilicon SEC driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC) += hisi_sec.o` enables the module/object when the kernel config is set; `hisi_sec-y = sec_algs.o sec_drv.o` links algorithm registration and platform-driver logic into one object.
- Integration role: this file defines the build boundary for the legacy SEC implementation.
- Risks: none in logic, but object composition shows `sec_algs.c` depends on symbols exported by `sec_drv.c`.
- Study notes: useful for identifying the minimal source set for the `CONFIG_CRYPTO_DEV_HISI_SEC` driver.

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_algs.c`
- Purpose: Linux crypto API frontend for the legacy SEC engine, currently implementing async `skcipher` algorithms (AES/DES/3DES in ECB/CBC/CTR/XTS).
- Important symbols/configuration: `sec_c_alg_cfgs[]` maps software enum values to BD bitfields; `sec_alg_tfm_ctx` carries DMA key material and a request template; `sec_request` and `sec_request_el` split large requests into <=`SEC_REQ_LIMIT` chunks; `sec_algs[]` registers the crypto algorithms with priority `4001`.
- Main flow: setkey allocates coherent DMA for keys and prebuilds a template; encrypt/decrypt path `sec_alg_skcipher_crypto()` maps/scatters buffers, splits large requests, builds hardware SGL chains, allocates BDs, queues them via `sec_queue_send()`, and completes via `sec_skcipher_alg_callback()`.
- Dependencies/integration: depends on `sec_drv.h` queue and descriptor types, DMA pools for HW SGLs, Linux crypto skcipher API, and queue callbacks from `sec_drv.c`.
- Risks: complex memory ownership across split SG lists, DMA mappings, and async completion; chaining modes update IVs in callback context; backlog admission condition is subtle and queue-space logic is easy to regress; comments note DES ECB is untested. `sec_send_request()` treats `-EAGAIN` as unexpected/dead path.
- Study notes: the critical concepts are BD templating, per-request splitting, and how software queues preserve chaining order when hardware queues are out-of-order.

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.c`
- Purpose: platform driver and hardware queue manager for the legacy SEC accelerator found on Hip06/Hip07.
- Important symbols/configuration: extensive MMIO register definitions for SEC common/SAA/queue blocks; `sec_hw_init()` programs clocks, reset, cache/QoS/hash settings, SAA enablement, and per-queue stream IDs; `sec_queue_*` helpers own ring memory, queue registers, and IRQs.
- Main flow: `sec_probe()` sets DMA mask, allocates `sec_dev_info`, creates a DMA pool for hardware SGLs, initializes base hardware, configures 16 queues, installs threaded IRQs, registers crypto algorithms, and publishes the device in a global array for queue allocation. `sec_remove()` reverses that.
- Dependencies/integration: platform bus with OF/ACPI match tables, `sec_algs_register()` / `sec_algs_unregister()`, IOMMU presence affecting hardware mode, and queue consumers calling `sec_queue_alloc_start_safe()` from algorithm contexts.
- Queue/completion role: `sec_queue_send()` writes BDs into the command ring; IRQ thread `sec_isr_handle()` consumes out-of-order completions, tracks reordered completions with `unprocessed`, and dispatches algorithm callbacks in original sequence.
- Risks: global device selection/load balancing is extremely simple and ignores NUMA/CPU locality; queue start/stop/IRQ sequencing is manual; completion ordering relies on bitmap bookkeeping and shared `expected`; multiple register helpers silently ignore invalid inputs; typo-like macros (`FROCE`) are cosmetic but signal older code quality.
- Study notes: read this as two layers: device-wide bootstrap (`sec_base_init`, `sec_hw_init`) and per-queue transport (`sec_queue_*`, IRQ path). The key ABI pieces are the ring layouts and queue pointer registers.

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.h`
- Purpose: shared public header for the legacy SEC driver and algorithm layer, defining BD layout, queue structures, SGL format, and exported queue/algo interfaces.
- Important symbols: `struct sec_bd_info` is the device BD wire format with all bitfield masks/shifts; `struct sec_queue`, `sec_queue_ring_*`, `sec_hw_sge`, `sec_hw_sgl`, `sec_request`, and `sec_request_el` define the runtime transport and async request bookkeeping; `enum sec_cipher_alg` maps software algorithm identities to hardware encodings.
- Dependencies/integration: consumed by both `sec_drv.c` and `sec_algs.c`; exposes queue APIs `sec_queue_send`, `sec_queue_can_enqueue`, `sec_queue_alloc_start_safe`, `sec_queue_stop_release`, and algorithm registration functions.
- Risks: hardware descriptor header is ABI-critical; duplicate `#define SEC_MAX_SGE_NUM` appears twice; comments mention some unused fields and future expansion, so structure changes must be very conservative.
- Study notes: this file is the best single reference for legacy SEC binary interface details and the contract between queue transport and crypto frontend.

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/Makefile`
- Purpose: Kbuild definition for the second-generation HiSilicon SEC driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC2) += hisi_sec2.o` and `hisi_sec2-objs = sec_main.o sec_crypto.o` show the module is split into device-management and crypto-operation sources.
- Integration role: establishes the build unit for the QM-based SEC2 implementation.
- Risks: none in logic; it indicates this generation is structurally separate from the legacy platform SEC driver.
- Study notes: useful as an entry point for locating SEC2 implementation files.

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec.h`
- Purpose: shared header for the QM-backed SEC2 driver, defining per-request/per-queue/per-context state and SEC2-specific SGL/request buffer layouts.
- Important symbols: `struct sec_alg_res` holds per-queue DMA scratch resources; `struct sec_hw_sge` / `sec_hw_sgl` define SEC2 hardware SGL format; `struct sec_req` is the central request object combining SQE payload, buffer mappings, cipher/AEAD substate, flags, and linkage; `struct sec_req_op` is the request-type vtable; `struct sec_ctx` and `sec_qp_ctx` tie crypto contexts to `hisi_qp` queues.
- Dependencies/integration: directly depends on generic QM (`linux/hisi_acc_qm.h`) and SEC crypto definitions from `sec_crypto.h`; the driver is clearly built on top of generic QM queue-pair allocation rather than the legacy standalone queue engine.
- ABI/binary relevance: SGL structs are aligned to `SEC_SGL_ALIGN_SIZE`; request union includes `struct sec_sqe` / `sec_sqe3`, implying hardware-version-specific SQE formats defined elsewhere; `enum sec_cap_type` and `enum sec_cap_table_type` model capability register semantics.
- Risks: many fields are DMA addresses and embedded hardware records, so ownership/lifetime bugs will be subtle; request object mixes cipher and AEAD paths in one union-heavy structure; half-queue split between encrypt/decrypt (`hlf_q_num`) means scheduling bugs could skew capacity.
- Study notes: this header shows SEC2’s architecture: generic QM transport underneath, request-op polymorphism above, and explicit fallback support in cipher/auth contexts.
