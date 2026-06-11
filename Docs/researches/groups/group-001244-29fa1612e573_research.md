## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.c`
- Purpose: QAT compression service lifecycle for one accelerator device. It allocates per-device compression instances, creates TX/RX rings from config, tracks instance refcounts, and plugs into the ADF service event system.
- Important symbols: `qat_compression_get_instance_node()` picks the least-loaded started device and least-used instance, with extra capability filtering for `QAT_ZSTD`/`QAT_LZ4S`; `qat_compression_create_instances()` reads `ADF_NUM_DC` and per-instance `ADF_DC*` ring config keys; `qat_compression_alloc_dc_data()` allocates a shared overflow/skid DMA buffer of `QAT_COMP_MAX_SKID`.
- Dependencies: ADF device manager/service APIs, config store (`adf_cfg_get_param_value()`), transport rings (`adf_create_ring()`/`adf_remove_ring()`), firmware message sizes from `icp_qat_fw.h`, and compression callbacks declared elsewhere (`qat_comp_alg_callback`).
- Integration role: runs on `ADF_EVENT_INIT`/`ADF_EVENT_SHUTDOWN`, stores instances on `accel_dev->compression_list`, and shares `accel_dev->dc_data` with all instances.
- Risks: `qat_compression_create_instances()` returns directly on several mid-loop failures instead of unwinding through `err`, so partially created instances/rings can leak; `qat_compression_alloc_dc_data()` frees `dc_data` with `devm_kfree()` even though it was allocated with `kzalloc_node()`, which is inconsistent and worth auditing.
- Study notes: the load-balancing policy is refcount-based, not per-ring depth based; NUMA preference is best-effort and falls back to any started device.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.h`
- Purpose: shared declarations for QAT compression instances.
- Important symbols: `struct qat_compression_instance` bundles TX/RX rings, owning `adf_accel_dev`, per-instance backlog, refcount, and shared `dc_data`; `QAT_COMP_MAX_SKID` defines the overflow buffer size.
- Dependencies: ADF device structures and `qat_algs_send.h` for `struct qat_instance_backlog`.
- Integration role: used by the compression service and by higher-level compression algorithm code that needs an instance plus the shared overflow buffer.
- Risks: `adf_hw_dev_has_compression()` relies on inverted semantics of `accel_capabilities_mask`; extended algorithm support like ZSTD/LZ4S is not handled here and is checked separately in `.c`.
- Study notes: `state` exists but is not used in the visible code; look elsewhere before assuming any state machine.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.c`
- Purpose: QAT crypto service lifecycle for symmetric and asymmetric rings. It creates per-device crypto instances, chooses instances by NUMA/load, and registers an ADF service handler.
- Important symbols: `qat_crypto_get_instance_node()` selects the least-loaded started device and least-used instance; `qat_crypto_vf_dev_config()` rejects non-default PF ring/service maps before calling `dev_config`; `qat_crypto_create_instances()` reads `ADF_NUM_CY` and per-instance `ADF_CY*` bank/size/ring keys.
- Dependencies: ADF config/transport/service APIs, Gen2 ring/service map constants, firmware request/response sizes, and callbacks `qat_alg_callback`/`qat_alg_asym_callback`.
- Integration role: populates `accel_dev->crypto_list` with instances containing symmetric (`sym_*`) and PKE (`pke_*`) rings; invoked from ADF `INIT` and `SHUTDOWN` events.
- Risks: ring sizes from config are halved before use (`>> 1`) for both symmetric and asymmetric queues, so misreading config units would cause undersized rings; the VF config path hard-fails on unsupported PF mappings instead of degrading.
- Study notes: unlike compression, the create path consistently unwinds via `goto err`, so the error handling here is cleaner.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.h`
- Purpose: shared crypto-instance and request definitions for QAT symmetric crypto offload.
- Important symbols: `struct qat_crypto_instance` carries four rings plus backlog/refcount; `struct qat_crypto_request` packages firmware request state, request/context unions for AEAD vs skcipher, buffer metadata, callback, IV storage, and per-request algorithm state.
- Dependencies: Linux crypto request types, firmware layout `struct icp_qat_fw_la_bulk_req`, algorithm context types declared elsewhere, and `qat_bl.h`/`qat_algs_send.h`.
- Integration role: request objects are the bridge between Linux crypto API requests and QAT firmware responses.
- Risks: `adf_hw_dev_has_crypto()` requires symmetric, asymmetric, and authentication capability bits all to be present; that is a strict gate and excludes partial-capability devices.
- Study notes: the IV is stored both as byte array and as two big-endian 64-bit halves, matching firmware-oriented packing needs.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_hal.c`
- Purpose: low-level QAT hardware abstraction for acceleration engines. It handles CSR access, reset/clock bring-up, mode programming, ustore/uword writes, micro-instruction execution, register access emulation, and chip-family-specific initialization.
- Important symbols: `qat_hal_chip_init()` selects per-device register layout and feature flags from PCI IDs; `qat_hal_clr_reset()` brings AEs out of reset and seeds baseline CSR state; `qat_hal_wr_uwords()` writes ECC-protected ustore words; `qat_hal_exec_micro_inst()` temporarily hijacks a context to run microcode for register/memory initialization.
- Dependencies: firmware loader handle structures, HAL/UCLO register macros, ADF MMIO helpers, PCI device IDs, and many chip-specific constants.
- Integration role: foundational layer below `qat_uclo.c`; firmware parsing/loading code depends on these helpers to program AE state, local memory, next-neighbor mode, and instruction store.
- Risks: extensive polling loops and timeout-based error handling make bring-up sensitive to hardware timing; the state save/restore logic in micro-instruction helpers is complex and easy to break; behavior depends heavily on `chip_info` being populated correctly for each PCI ID.
- Study notes: the static `inst`/`inst_4b` arrays are tiny microprogram templates used to clear GPRs and batch-initialize local memory, not firmware payloads themselves.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_mig_dev.c`
- Purpose: exported wrapper API for VF migration devices.
- Important symbols: `qat_vfmig_create()` resolves `pci_dev` to `adf_accel_dev`, validates the full `qat_migdev_ops` table, allocates `struct qat_mig_dev`, and stores `vf_id`; the other functions are thin forwards into the ops table.
- Dependencies: `linux/qat/qat_mig_dev.h`, ADF device manager, and a per-device `GET_VFMIG_OPS(accel_dev)` implementation supplied elsewhere.
- Integration role: provides a common exported ABI for migration users while keeping hardware-specific behavior behind ops callbacks.
- Risks: wrappers assume `mdev` is valid and initialized; lifetime management is minimal, with `qat_vfmig_destroy()` only doing `kfree()`.
- Study notes: create-time validation is strict and requires every operation to be present, including save/load of both state and setup.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_uclo.c`
- Purpose: firmware object loader/parser for QAT. It understands UOF, SUOF, and MOF container formats, validates compatibility/checksums, maps images and init tables, initializes AE memory/registers, and loads/authenticates firmware.
- Important symbols: `qat_uclo_map_obj()` is the top-level entry that optionally resolves an object from MOF and then chooses SUOF vs UOF based on `fw_auth`; `qat_uclo_parse_uof_obj()` builds in-memory image mappings; `qat_uclo_wr_all_uimage()` dispatches authenticated SUOF loading or raw UOF programming; `qat_uclo_build_auth_desc_*()` constructs FCU authentication descriptors for RSA or dual-sign images.
- Dependencies: `qat_hal.c`, firmware format headers (`icp_qat_uclo.h`), anti-rollback checks, PCI ID-based compatibility logic, DMA-coherent allocations for auth chunks, and many internal object-handle structures.
- Integration role: this is the firmware ingestion layer used after HAL setup. It translates binary firmware/container formats into AE ustore contents, local memory initialization, register initialization, and FCU-authenticated load operations.
- Risks: heavy pointer arithmetic over packed binary formats, many ownership/cleanup paths, and broad use of `-EINVAL`/`-ENOMEM` on parse failures make debugging subtle corruption hard; unsupported UOF features are rejected outright, including imported variables, neighbor register tables, `INIT_EXPR`, shared control store, and reloadable modes.
- Study notes: authenticated and unauthenticated chips follow materially different paths; SUOF loading uses FCU auth/load commands, while UOF loading writes ustore/local memory directly through HAL helpers.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/Makefile`
- Purpose: build glue for the DH895xCC PF driver.
- Important configuration: `CONFIG_CRYPTO_DEV_QAT_DH895xCC` builds `qat_dh895xcc.o` from `adf_drv.o` and `adf_dh895xcc_hw_data.o`.
- Integration role: ties the PCI driver and hardware-data table into one module.
- Study notes: no extra helper objects are listed here; most shared logic lives in common QAT code outside this directory.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.c`
- Purpose: populates `struct adf_hw_device_data` for the DH895xCC PF device.
- Important symbols: `get_accel_mask()`/`get_ae_mask()` decode fuses; `get_accel_cap()` derives crypto/compression capabilities from legacy fuses; `enable_vf2pf_interrupts()`/`disable_*vf2pf_interrupts()` implement PF-side VF messaging interrupt masking; `adf_init_hw_data_dh895xcc()` wires up all PF ops and Gen2 helpers.
- Dependencies: ADF Gen2 config/CSR/PF-VF helpers, admin/arbiter/heartbeat support, PCI config space, and local constants from the header.
- Integration role: this file is the per-SKU binding layer between the generic ADF/QAT core and DH895xCC-specific limits, BAR layout, firmware names, interrupt behavior, and reset/config callbacks.
- Risks: capability reporting is fuse-driven and strict; a mistake in fuse interpretation changes advertised services. The VF2PF interrupt masking logic is hardware-workaround-heavy and easy to regress.
- Study notes: `thrd_to_arb_map` is static policy data for arbiter servicing; `clock_frequency` is fixed to `ADF_DH895X_AE_FREQ`, which feeds heartbeat/timestamp timing.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.h`
- Purpose: hardware constants and prototypes for DH895xCC PF support.
- Important symbols/configuration: BAR IDs, fuse masks/shifts, engine/accelerator counts, VF2PF interrupt bit helpers, AE-to-function mapping register counts, fixed AE frequency, and firmware filenames `qat_895xcc.bin` / `qat_895xcc_mmp.bin`.
- Integration role: shared constant source for PF probe/hardware-data setup.
- Study notes: the interrupt mask macros split VF bits across lower and upper error registers, matching the helper logic in `.c`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_drv.c`
- Purpose: PCI driver for the DH895xCC PF device.
- Important symbols: `adf_probe()` allocates `adf_accel_dev`, initializes hardware data, validates fuse-derived masks, creates config state, enables PCI/DMA/BARs, and calls `adf_dev_up(accel_dev, true)`; `adf_remove()`/`adf_shutdown()` drive teardown.
- Dependencies: PCI core, ADF device manager/config/debugfs/core lifecycle, DH895xCC hardware-data setup, and firmware names from the header.
- Integration role: entry point that binds the PF hardware into the generic QAT stack and triggers higher-level service initialization.
- Risks: cleanup paths are deep and stateful, so error unwinding is easy to break; probe rejects devices on memoryless NUMA nodes when the system has multiple nodes; only the DH895XCC PCI ID is accepted.
- Study notes: `MODULE_FIRMWARE()` advertises both AE and MMP firmware blobs, and `request_module("intel_qat")` suggests a dependency on the common module.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/Makefile`
- Purpose: build glue for the DH895xCC VF driver.
- Important configuration: `CONFIG_CRYPTO_DEV_QAT_DH895xCCVF` builds `qat_dh895xccvf.o` from `adf_drv.o` and `adf_dh895xccvf_hw_data.o`.
- Integration role: packages VF-specific PCI probe logic plus VF hardware-data definitions.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.c`
- Purpose: populates `struct adf_hw_device_data` for the DH895xCC virtual function.
- Important symbols: fixed one-accelerator/one-engine mask getters, VF-specific BAR/ring layout, no-op PF-only ops, and `send_admin_init`/`disable_iov` wired to VF2PF notification helpers.
- Dependencies: ADF Gen2 VF PF/VF helpers and CSR/DC init helpers.
- Integration role: VF counterpart to PF hardware-data setup, advertising a reduced capability and delegating management to the PF.
- Risks: many operations are deliberately no-ops, so any caller assuming PF-like functionality on a VF would be wrong.
- Study notes: `adf_devmgr_update_class_index()` is called on both init and cleanup, so class indexing matters for VF enumeration.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.h`
- Purpose: constants and prototypes for DH895xCC VF support.
- Important symbols/configuration: one-bank, one-engine, one-accelerator layout; BAR IDs; RX ring offset and TX mask.
- Integration role: provides the compact VF hardware limits consumed by the VF hardware-data initializer.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_drv.c`
- Purpose: PCI driver for the DH895xCC VF device.
- Important symbols: `adf_probe()` allocates a VF `adf_accel_dev`, resolves the PF via `pdev->physfn`, initializes VF hardware data, enables PCI/DMA/BARs, initializes `vf.msg_received`, and calls `adf_dev_up(accel_dev, false)`; `adf_remove()` flushes VF work, tears down, and frees.
- Dependencies: PCI core, ADF device manager/config/debugfs, VF PF/VF messaging support, and VF hardware-data setup.
- Integration role: brings a VF into the generic QAT stack while linking it to its PF-owned management path.
- Risks: teardown depends on PF linkage via `physfn`; probe/cleanup paths are similar to PF but with extra PF/VF coordination, which increases failure-mode complexity.
- Study notes: unlike the PF driver, this one has no shutdown/error-handler/SR-IOV callbacks in the visible code.

## `sources/bpf-next/drivers/crypto/loongson/Kconfig`
- Purpose: exposes the Loongson RNG driver as `CRYPTO_DEV_LOONGSON_RNG`.
- Important configuration: tristate, depends on `MFD_LOONGSON_SE`.
- Integration role: enables the platform RNG driver only when the Loongson security-engine MFD is present.

## `sources/bpf-next/drivers/crypto/loongson/Makefile`
- Purpose: build glue for the Loongson RNG driver.
- Important configuration: `CONFIG_CRYPTO_DEV_LOONGSON_RNG` builds `loongson-rng.o`.

## `sources/bpf-next/drivers/crypto/loongson/loongson-rng.c`
- Purpose: crypto RNG driver on top of the Loongson security engine.
- Important symbols: global `rng_devices` tracks all available hardware instances and whether the crypto RNG algorithm has been registered; `loongson_rng_generate()` issues repeated engine commands until `dlen` bytes are filled; `loongson_rng_seed()` writes seed material into the engine buffer; `loongson_rng_init()` picks the least-used RNG instance.
- Dependencies: `loongson_se_engine` init/command APIs from the MFD, Linux crypto RNG API, platform driver framework, and engine-owned command/data buffers.
- Integration role: exposes hardware RNG as crypto API algorithm `"stdrng"` / `"loongson_stdrng"` and multiplexes multiple devices behind one registered algorithm.
- Risks: there is no visible `.remove` path, so the global device list and crypto registration are never undone here; `loongson_rng_init()` assumes the list is non-empty once the algorithm is registered and would dereference `ctx->rng` otherwise.
- Study notes: `src`/`slen` are ignored by `generate()`, which is normal for RNG generate callbacks; seeding enforces a minimum of `SE_SEED_SIZE` bytes.

## `sources/bpf-next/drivers/crypto/marvell/Kconfig`
- Purpose: Kconfig entry point for Marvell crypto drivers.
- Important configuration: umbrella symbol `CRYPTO_DEV_MARVELL`, plus selectable CESA, OcteonTX CPT, and OcteonTX2 CPT drivers with their architecture and crypto-library dependencies.
- Integration role: organizes three distinct Marvell hardware families under one menu/namespace.
- Study notes: only CESA-related implementation is visible in this work item.

## `sources/bpf-next/drivers/crypto/marvell/Makefile`
- Purpose: top-level build routing for Marvell crypto drivers.
- Important configuration: dispatches to `cesa/`, `octeontx/`, and `octeontx2/` subdirectories based on Kconfig.

## `sources/bpf-next/drivers/crypto/marvell/cesa/Makefile`
- Purpose: build glue for Marvell CESA.
- Important configuration: `CONFIG_CRYPTO_DEV_MARVELL_CESA` builds `marvell-cesa.o` from `cesa.o`, `cipher.o`, `hash.o`, and `tdma.o`.
- Integration role: combines the core engine, cipher algorithms, hashing, and TDMA support into one module.

## `sources/bpf-next/drivers/crypto/marvell/cesa/cesa.c`
- Purpose: core Marvell CESA engine driver. It owns device/engine probe, IRQ handling, queueing, engine rearming, SRAM/DMA resources, and algorithm registration.
- Important symbols: `mv_cesa_queue_req()` enqueues async crypto requests and optionally chains TDMA work; `mv_cesa_int()` is the threaded interrupt handler that processes the active request, rearms the engine, and completes pending requests; capability tables (`orion_caps`, `kirkwood_caps`, `armada_*_caps`) define supported algorithms and engine counts by SoC.
- Dependencies: `cesa.h`, platform/OF/MBUS APIs, DMA pools, clocks, threaded IRQs, scatterlists, and crypto algorithm registration.
- Integration role: singleton device layer (`cesa_dev`) below cipher/hash implementations; it creates per-engine queues and SRAM mappings, then registers the skcipher/ahash algorithms exported by companion files.
- Risks: only one CESA device is allowed globally; interrupt/completion logic mixes active request state, backlog handling, and a software complete queue, so ordering bugs would be subtle; probe cleanup must release per-engine SRAM resources correctly.
- Study notes: TDMA is optional by SoC; when unavailable, requests fall back to a standard SRAM-copy path.

## `sources/bpf-next/drivers/crypto/marvell/cesa/cesa.h`
- Purpose: shared register definitions, SRAM layout, descriptor formats, request/context structs, and inline helpers for the Marvell CESA driver.
- Important symbols: register offsets and bitfields for SA/TDMA blocks; documented SRAM layout for cipher and hash operations; `struct mv_cesa_op_ctx`, `struct mv_cesa_tdma_desc`, `struct mv_cesa_engine`, and `struct mv_cesa_req_ops`; helpers like `mv_cesa_adjust_op()`, `mv_cesa_select_engine()`, and TDMA iterator utilities.
- Dependencies: Linux crypto hash/skcipher internals, DMA pool types, and companion `hash.c`/`tdma.c` code declared via prototypes.
- Integration role: common internal ABI across `cesa.c`, `cipher.c`, and the unseen hash/TDMA modules.
- Risks: heavy use of global `cesa_dev` and packed bitfield macros means offset mistakes directly affect hardware programming; `CESA_SA_SRAM_PAYLOAD_SIZE` is computed from global device state, not per-engine state.
- Study notes: the driver distinguishes `CESA_STD_REQ` vs `CESA_DMA_REQ` purely by whether a TDMA chain exists.

## `sources/bpf-next/drivers/crypto/marvell/cesa/cipher.c`
- Purpose: DES/3DES/AES skcipher implementations for Marvell CESA, supporting both direct SRAM and TDMA-backed async execution.
- Important symbols: context types `mv_cesa_des_ctx`, `mv_cesa_des3_ctx`, `mv_cesa_aes_ctx`; request ops table `mv_cesa_skcipher_req_ops`; standard-path functions `mv_cesa_skcipher_std_step()`/`_process()`; DMA-chain builder `mv_cesa_skcipher_dma_req_init()`; algorithm registrations for `ecb/cbc` DES, 3DES, and AES.
- Dependencies: `cesa.h`, Linux AES/DES helpers, DMA mapping API, and the core queueing/TDMA helpers from other CESA files.
- Integration role: installed by `mv_cesa_add_algs()` in `cesa.c`; transforms Linux skcipher requests into CESA descriptors, SRAM contents, or TDMA chains.
- Risks: only block-aligned `cryptlen` is accepted; DMA init and cleanup paths are multi-step and easy to leak on partial failure; IV handling depends on completion logic copying updated IVs back from SRAM or the last DMA op context.
- Study notes: AES decryption uses the expanded decrypt schedule from `crypto_aes_ctx`; the standard path rewrites only the descriptor after the first chunk when `skip_ctx` becomes true.
