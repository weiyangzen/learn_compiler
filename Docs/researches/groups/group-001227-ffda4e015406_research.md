## `sources/bpf-next/drivers/crypto/caam/caamprng.c`
- Purpose: exposes the CAAM/SEC4 RNG block as a Linux `crypto_rng` algorithm named `stdrng`/`prng-caam`, with generate and reseed paths backed by job-ring descriptors.
- Important symbols: `caam_prng_generate()` allocates a JR, DMA-maps a temporary buffer, builds a descriptor with `append_operation(...OP_ALG_ALGSEL_RNG...)` plus `append_fifo_store(...FIFOST_TYPE_RNGSTORE)`, waits on `completion`, then copies into caller memory. `caam_prng_seed()` is really a reseed trigger and rejects nonzero seed length.
- Dependencies: crypto RNG API (`struct rng_alg`), JR transport (`caam_jr_alloc/free/enqueue`), descriptor helpers from `desc_constr.h`, CAAM error translation via `caam_jr_strstatus()`, and hardware capability detection via `caam_drv_private`/register reads.
- Integration role: registered once globally through `caam_prng_register()` from the broader CAAM stack after controller probing confirms an RNG instance exists; `caam_prng_unregister()` only unregisters if `registered` was set.
- Risks: descriptor and DMA lengths use `dlen` while the bounce buffer is allocated at `aligned_dlen`; that is safe for allocation size but worth tracking for cache-coherency assumptions. `src`/`slen` in `generate()` are unused by design. `cra_ctxsize` advertises `struct caam_prng_ctx`, but the implementation uses stack-local contexts instead of TFM context storage.
- Study notes: compare this crypto-API RNG path with `caamrng.c` to understand why one serves `crypto_rng` consumers and the other serves `hw_random`.

## `sources/bpf-next/drivers/crypto/caam/caamrng.c`
- Purpose: implements a hardware RNG provider for the Linux `hwrng` framework, using CAAM job rings for synchronous reads and a `kfifo` plus workqueue refill path for nonblocking reads.
- Important symbols: `struct caam_rng_ctx` owns the `hwrng`, JR device, two descriptors, worker, and FIFO. `caam_rng_read_one()` always requests `CAAM_RNG_MAX_FIFO_STORE_SIZE` bytes, submits a JR job, and returns either an error or the byte count. `caam_read()` switches between direct blocking reads and FIFO-backed async reads.
- Dependencies: `linux/hw_random.h`, DMA APIs, `kfifo_dma_in_prepare/finish`, workqueues, JR enqueue/completion flow, and capability detection through `caam_drv_private`.
- Integration role: `caam_rng_init(struct device *ctrldev)` is controller-scoped setup guarded by `devres_open_group`; it registers `"rng-caam"` with `devm_hwrng_register()`, and `jr.c` conditionally tears it down on JR removal/PM events if that JR was used for hwrng.
- Risks: `caam_rng_read_one()` ignores the caller’s `len` and hard-sets it to 16 bytes, so callers asking for smaller buffers rely on surrounding code to pass storage large enough. Async refill uses `sg_virt(&sg[0])` from `kfifo_dma_in_prepare()`, which is efficient but tightly coupled to FIFO scatterlist behavior. Error handling in async refill drops failures silently.
- Study notes: the optional `CONFIG_CRYPTO_DEV_FSL_CAAM_RNG_TEST` block is a built-in smoke test only; it is not a formal entropy quality test.

## `sources/bpf-next/drivers/crypto/caam/compat.h`
- Purpose: umbrella include that centralizes Linux kernel, crypto, networking, DMA, and platform headers used across the CAAM driver family.
- Important symbols/configuration: there are no functions or macros beyond the include guard; the file’s value is in normalizing dependencies such as crypto internal APIs, `hw_random`, OF/platform headers, DMA/IOMMU, and `xfrm`.
- Dependencies: directly pulls in a broad set of kernel interfaces, so including this header effectively opts a source file into much of the CAAM driver’s subsystem surface.
- Integration role: used as a common compatibility layer in most CAAM sources to reduce repetitive includes and keep per-file include lists shorter.
- Risks: broad includes increase compile coupling and make it harder to see a translation unit’s true dependencies; header churn in one subsystem can impact many CAAM files.
- Study notes: this file is structural, not behavioral; most code understanding effort belongs in the companion headers like `regs.h`, `desc.h`, and `intern.h`.

## `sources/bpf-next/drivers/crypto/caam/ctrl.c`
- Purpose: top-level CAAM controller driver. It probes hardware, maps register blocks, detects SoC/era/features, initializes RNG state handles, enables QI/JR-related functionality, handles PM save/restore, and populates child platform devices.
- Important symbols: `run_descriptor_deco0()` executes descriptors directly on DECO0 for RNG instantiate/deinstantiate flows. `instantiate_rng()`/`deinstantiate_rng()` manage RNG4 state handles. `kick_trng()` programs entropy/self-test thresholds. `caam_ctrl_rng_init()` coordinates repeated instantiation attempts with adaptive entropy delay. `caam_probe()` is the main integration hub.
- Dependencies: OF/platform framework, register definitions in `regs.h`, descriptor construction helpers, internal driver state from `intern.h`, debugfs support, optional DPAA/QI support, MC bus versioning, clock bulk APIs, IOMMU, PM hooks, and device-tree/SOC matching.
- Integration role: owns the controller-wide `caam_drv_private`, exports `caam_dpaa2`, sets globals like `caam_ptr_sz` and `caam_little_end` indirectly via probe-time register inspection, initializes debugfs, QI presence, blob support, RNG state, and then spawns JR child devices with `devm_of_platform_populate()`.
- Risks: probe behavior is heavily platform-conditional (`mc_en`, `optee_en`, `virt_en`, i.MX page0 access, clock tables, entropy delay quirks), so regressions can be very SoC-specific. RNG init loops on `-EAGAIN` and mutates TRNG parameters dynamically; failures here block controller bring-up. PM resume removes/re-adds RNG deinstantiation actions, which is subtle resource lifecycle logic.
- Study notes: this is the control-plane anchor for the subset. Read it together with `intern.h`, `jr.c`, and `caamrng.c` to understand ownership boundaries between controller, job rings, and consumers.

## `sources/bpf-next/drivers/crypto/caam/ctrl.h`
- Purpose: minimal public control-plane header.
- Important symbols: only exports `extern bool caam_dpaa2;`.
- Dependencies: none beyond the include guard.
- Integration role: lets other CAAM modules query whether the controller detected a DPAA2 environment without pulling in `intern.h`.
- Risks: the header deliberately exposes very little; most controller state remains private, so readers must use `intern.h` for real internal interactions.
- Study notes: this file mainly marks the intended public boundary of the controller backend.

## `sources/bpf-next/drivers/crypto/caam/debugfs.c`
- Purpose: exports controller and optional QI runtime counters/state through debugfs.
- Important symbols: `caam_debugfs_u32_get()`/`caam_debugfs_u64_get()` apply CAAM endianness conversion before exposing register-backed values. `caam_debugfs_init()` creates `ctl/` entries for request/byte counters, fault registers, and raw key blobs. Under QI builds, `times_congested` and `caam_debugfs_qi_congested()` track congestion events.
- Dependencies: debugfs, CAAM register layout, `caam32_to_cpu`/`caam64_to_cpu`, and `caam_drv_private` fields for key blob wrappers.
- Integration role: called from controller probe after debugfs root creation; optional QI init adds `qi_congested` under the controller debugfs node.
- Risks: on systems without OP-TEE protection it exposes KEK/TKEK/TDSK contents through debugfs blobs, which is intentional for non-secure debugging but security-sensitive. The code assumes backing registers remain mapped and valid for debugfs lifetime.
- Study notes: debugfs output is mostly direct register plumbing, useful for runtime inspection rather than core algorithm behavior.

## `sources/bpf-next/drivers/crypto/caam/debugfs.h`
- Purpose: conditional declarations for CAAM debugfs helpers.
- Important symbols/configuration: `caam_debugfs_init()` is a no-op stub when `CONFIG_DEBUG_FS` is disabled; QI-specific hooks are stubbed unless both `CONFIG_DEBUG_FS` and `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API_QI` are enabled.
- Dependencies: forward declarations only.
- Integration role: keeps callers simple by eliminating local `#ifdef` blocks around debugfs calls.
- Risks: none beyond normal conditional-compilation behavior.
- Study notes: this header shows the intended optionality of debug instrumentation across the CAAM stack.

## `sources/bpf-next/drivers/crypto/caam/desc.h`
- Purpose: master constant catalog for CAAM descriptor encoding: command opcodes, bit fields, protocol identifiers, RNG/AEAD/hash modes, move/math/jump semantics, protocol PCL values, and FIFO/NFIFO formats.
- Important symbols/configuration: defines the binary ABI for descriptor words, including `CMD_*`, `HDR_*`, `OP_ALG_*`, `FIFOST_TYPE_RNGSTORE`, `OP_PCLID_RSA*`, TLS/IPsec protocol IDs, and many field masks/shifts. `MAX_CAAM_DESCSIZE` and `KEK_BLOCKSIZE` are key sizing anchors.
- Dependencies: none internally; consumed by descriptor constructors and any code that manually reasons about job/shared descriptor contents.
- Integration role: foundational ABI header for the whole driver family. Files like `desc_constr.h`, `ctrl.c`, `caamprng.c`, `pkc_desc.c`, and `key_gen.c` build descriptors by composing these constants.
- Risks: this file is effectively hardware ABI. Any wrong constant or mismatched shift/mask corrupts descriptor semantics. It is also dense and long, so local mistakes are hard to audit without hardware manuals.
- Study notes: treat it as a reference table, not a narrative source file. For behavior, pair it with actual constructor usage in `desc_constr.h` and the descriptor-emitting `.c` files.

## `sources/bpf-next/drivers/crypto/caam/desc_constr.h`
- Purpose: inline descriptor-building toolkit layered on top of `desc.h`; it turns raw bit definitions into higher-level append/init helpers for job/shared descriptors and protocol blocks.
- Important symbols: `init_job_desc*()`, `append_ptr()`, `append_operation()`, `append_fifo_store()`, sequence-pointer helpers, raw immediate helpers, jump/move target patching, math command builders, `desc_inline_query()`, and `append_proto_dkp()`. Globals `caam_little_end` and `caam_ptr_sz` govern pointer size and immediate layout.
- Dependencies: `desc.h`, `regs.h`, exported globals from `error.c`, and DMA address conversion helpers. It is header-only and widely inlined.
- Integration role: the common construction layer used by RNG, PKC, key-generation, and controller-side DECO execution logic. It hides pointer-size differences and descriptor length bookkeeping.
- Risks: descriptor header length updates happen incrementally and depend on exact word accounting; bugs here propagate everywhere. The helpers rely on global runtime state (`caam_ptr_sz`, endianness), so using them before controller probe would be unsafe.
- Study notes: this is the most important companion to `desc.h`. Understanding `append_cmd` + header word-count mutation explains most CAAM descriptor emitters in the subset.

## `sources/bpf-next/drivers/crypto/caam/dpseci-debugfs.c`
- Purpose: debugfs support for DPAA2 SEC interface queue statistics.
- Important symbols: `dpseci_dbg_fqs_show()` prints pending frame/byte counts for each Rx and Tx VFQID using `dpaa2_io_query_fq_count()`. `dpaa2_dpseci_debugfs_init()` creates a root dir named after the device and a `fq_stats` file.
- Dependencies: debugfs, seq_file helpers via `DEFINE_SHOW_ATTRIBUTE`, DPAA2 private state from `caamalg_qi2.h`, and DPAA2 I/O query APIs.
- Integration role: optional observability for DPSECI-backed CAAM operation on DPAA2 systems.
- Risks: query failures are silently skipped per queue, so output may be partial without an explicit error summary.
- Study notes: this file is narrowly scoped; the operational meaning of the queues depends on the larger DPAA2 CAAM path not shown here.

## `sources/bpf-next/drivers/crypto/caam/dpseci-debugfs.h`
- Purpose: conditional prototypes for DPSECI debugfs setup/teardown.
- Important symbols/configuration: functions become no-op stubs when `CONFIG_DEBUG_FS` is disabled.
- Dependencies: `caamalg_qi2.h` for `struct dpaa2_caam_priv`.
- Integration role: allows DPAA2 CAAM code to call debugfs hooks unconditionally.
- Risks: none beyond the usual build-time optionality.
- Study notes: like `debugfs.h`, this is purely scaffolding.

## `sources/bpf-next/drivers/crypto/caam/dpseci.c`
- Purpose: Management Complex command wrapper for DPSECI objects, translating high-level control/query requests into MC command headers and payload structs.
- Important symbols: `dpseci_open/close/enable/disable/reset/is_enabled`, queue configuration getters/setters, SEC attribute query, API version query, and congestion notification setters/getters. Each function fills `struct fsl_mc_command`, encodes fields/endian conversions, calls `mc_send_command()`, and decodes responses.
- Dependencies: MC bus command transport, `dpseci.h` public API types, and `dpseci_cmd.h` command IDs/payload layouts/bitfield helpers.
- Integration role: low-level ABI shim between Linux CAAM code and NXP Management Complex firmware for DPAA2 SEC objects.
- Risks: this code is mostly mechanical but ABI-sensitive; any mismatch with `dpseci_cmd.h` packing or field encoding breaks firmware interaction. Error handling is thin by design and simply propagates MC command failures.
- Study notes: use this together with `dpseci_cmd.h` to understand the exact on-wire layout; this file itself adds almost no business logic.

## `sources/bpf-next/drivers/crypto/caam/dpseci.h`
- Purpose: public C API for controlling DPSECI objects and describing their attributes, queues, destinations, SEC capabilities, and congestion notifications.
- Important symbols/configuration: queue count limit `DPSECI_MAX_QUEUE_NUM`, object/queue option flags, `enum dpseci_dest`, `struct dpseci_rx_queue_cfg/attr`, `struct dpseci_tx_queue_attr`, `struct dpseci_sec_attr`, congestion mode flags, and `struct dpseci_congestion_notification_cfg`.
- Dependencies: basic integer/kernel types and the MC I/O forward declaration.
- Integration role: external interface consumed by DPAA2 CAAM code and backed by `dpseci.c`.
- Risks: several fields have meaning only when paired with specific option bits; callers must respect those contracts because the implementation does not enforce deep validation.
- Study notes: the comments are substantive and effectively part of the API contract.

## `sources/bpf-next/drivers/crypto/caam/dpseci_cmd.h`
- Purpose: defines DPSECI Management Complex command/version IDs, packed request/response payload structs, and bitfield helper macros.
- Important symbols: `DPSECI_VER_MAJOR/MINOR`, `DPSECI_CMD_V1/V2`, command IDs like `DPSECI_CMDID_GET_SEC_ATTR`, helpers `dpseci_set_field()`/`dpseci_get_field()`, and payload layouts such as `struct dpseci_cmd_queue` and `struct dpseci_cmd_congestion_notification`.
- Dependencies: kernel endian types/macros and MC command conventions.
- Integration role: binary contract layer used by `dpseci.c` to speak to firmware.
- Risks: layout and field-size mistakes are ABI bugs. The macros mutate the destination variable with OR logic, so callers must start from zeroed fields.
- Study notes: this is the exact reference for MC payload packing in this subset.

## `sources/bpf-next/drivers/crypto/caam/error.c`
- Purpose: CAAM error decoding and optional scatterlist dump support, plus storage/export of global driver state bits `caam_little_end`, `caam_imx`, and `caam_ptr_sz`.
- Important symbols: `caam_dump_sg()` under `DEBUG`, error text tables for descriptor/QI/CHA/RNG errors, per-source reporters (`report_ccb_status`, `report_deco_status`, `report_qi_status`), and `caam_strstatus()` dispatcher keyed by `JRSTA_SSRC_SHIFT`.
- Dependencies: register/status definitions from `regs.h`, descriptor constants from `desc.h`, kernel logging APIs, and scatterlist/highmem helpers.
- Integration role: shared error translation service used by JR/QI consumers, RNG code, and key-generation callbacks to turn raw status words into logs and errno-style return codes.
- Risks: some status sources remain unimplemented (`jump`, `jr`, `condition code`) and log generic placeholders. `caam_strstatus()` always returns `-EINVAL` for most decoded errors except specific ICV failures, so callers lose some status granularity.
- Study notes: this file also owns the runtime globals that descriptor construction depends on, making it more central than the name suggests.

## `sources/bpf-next/drivers/crypto/caam/error.h`
- Purpose: public declarations for CAAM error decoding/dumping and a small hash-classifier helper.
- Important symbols: `caam_strstatus()`, convenience macros `caam_jr_strstatus` and `caam_qi2_strstatus`, `caam_dump_sg()`, and `is_mdha()` for checking whether an algorithm type selects the MDHA class.
- Dependencies: `desc.h` for `OP_ALG_*` constants.
- Integration role: common include for modules that need to log or classify CAAM failures.
- Risks: `CAAM_ERROR_STR_MAX` is declared here but not exercised in the visible subset.
- Study notes: the public API is intentionally small; most error knowledge stays private in `error.c`.

## `sources/bpf-next/drivers/crypto/caam/intern.h`
- Purpose: internal shared state and feature declarations for CAAM controller, job ring, RNG, crypto-engine, PM save state, and optional subsystem init hooks.
- Important symbols/configuration: `JOBR_DEPTH` from Kconfig, `CRYPTO_ENGINE_MAX_QLEN`, `struct caam_jrentry_info`, `struct caam_drv_private_jr`, `struct caam_ctl_state`, and `struct caam_drv_private`. Conditional init/exit prototypes or stubs gate algapi/hash/PKC/RNG/PRNG/QI support by Kconfig. `caam_get_dma_mask()` derives DMA width from `caam_ptr_sz`, `caam_dpaa2`, and OF compatibles.
- Dependencies: controller public header, crypto-engine, clock bulk data, debugfs wrappers, register-layout types from headers not shown here, and many Kconfig symbols.
- Integration role: this is the main private contract between `ctrl.c`, `jr.c`, RNG modules, debugfs, and other algorithm backends.
- Risks: large shared structs make cross-module coupling high. Several fields (`rng4_sh_init`, `virt_en`, `no_page0`, `optee_en`, PM state) drive subtle behavior across probe/suspend/resume paths.
- Study notes: for architecture-level understanding, this header is the best map of what state exists and who likely owns it.

## `sources/bpf-next/drivers/crypto/caam/jr.c`
- Purpose: job-ring transport backend. It probes JR devices, allocates/coherently maps input/output rings, handles interrupts and completion dequeue, load-balances JR allocation to consumers, and registers higher-level CAAM algorithms once at least one JR is active.
- Important symbols: global `driver_data` JR list, `register_algs()`/`unregister_algs()` with `active_devs`, `caam_jr_enqueue()` for submitting descriptors, `caam_jr_dequeue()` tasklet for completion matching, `caam_jr_alloc/free()` for consumer access, and PM-aware `caam_jr_suspend/resume()`.
- Dependencies: OF/platform/IRQ APIs, DMA mapping, ring register helpers from `regs.h`, descriptor headers for length extraction, internal state from `intern.h`, and crypto-engine.
- Integration role: central execution engine for all non-QI CAAM operations in this subset. RNG, PRNG, key generation, and likely other crypto APIs submit descriptors through this layer.
- Risks: completion matching searches software ring entries by DMA descriptor address and assumes uniqueness until unmapped; ordering and memory barriers are critical. Interrupt handler BUGs on JR error instead of recovering. Removal bails out if `tfm_count` is nonzero, warning that users may crash. PM logic has special cases for CAAM reset and OP-TEE reuse.
- Study notes: `caam_jr_enqueue()` and `caam_jr_dequeue()` are the hot path. Pay attention to `wmb()` before `inpring_jobadd`; the comment documents a real hardware ordering issue.

## `sources/bpf-next/drivers/crypto/caam/jr.h`
- Purpose: small public API for JR allocation and enqueue.
- Important symbols: `caam_jr_alloc()`, `caam_jr_free()`, and `caam_jr_enqueue()` callback contract.
- Dependencies: kernel `struct device`, `u32`.
- Integration role: consumer-facing entry point used by RNG/PRNG/keygen and likely other CAAM algorithm modules.
- Risks: none in the header itself; callers must obey the DMAable descriptor requirements documented in `jr.c`.
- Study notes: this is the narrow abstraction boundary for JR-backed consumers.

## `sources/bpf-next/drivers/crypto/caam/key_gen.c`
- Purpose: submits CAAM jobs to derive MDHA split HMAC keys (ipad/opad form) from an input key.
- Important symbols: `split_key_done()` completion callback translates JR status via `caam_jr_strstatus()`. `gen_split_key()` computes target lengths using `split_key_len()`/`split_key_pad_len()`, copies input into output, DMA-maps the working buffer bidirectionally, emits a small job descriptor, waits for completion, and leaves the derived key in-place.
- Dependencies: JR transport, error decoding, descriptor constructors, and hash-specific sizing from `key_gen.h`.
- Integration role: helper utility for higher-level CAAM auth/HMAC implementations that need hardware-produced split keys.
- Risks: output buffer is reused as both source and destination and must be large enough for the padded split key; `max_keylen` is the caller’s only guard. Descriptor allocation size is manual (`6` commands plus `2` pointers), so future descriptor edits require careful resizing.
- Study notes: the inline descriptor trace in the comment is useful for correlating the emitted helper calls with raw CAAM words.

## `sources/bpf-next/drivers/crypto/caam/key_gen.h`
- Purpose: declarations and small inline helpers for split-key generation.
- Important symbols: `split_key_len()` maps MDHA hash selector subtypes to pad lengths, `split_key_pad_len()` aligns to 16 bytes, `struct split_key_result` packages completion state, and function prototypes expose the async callback and generator.
- Dependencies: `OP_ALG_ALGSEL_*` constants and `ALIGN`.
- Integration role: consumed by `key_gen.c` and higher-level code that prepares `struct alginfo`.
- Risks: `split_key_len()` assumes the hash selector index maps cleanly into the local `mdpadlen[]` table; invalid selectors would index unpredictably if not validated earlier.
- Study notes: the sizing logic is tiny but security-relevant because callers must allocate enough room for padded split keys.

## `sources/bpf-next/drivers/crypto/caam/pdb.h`
- Purpose: defines protocol data block layouts and option bits for CAAM protocol offload descriptors: IPsec, WiFi, WiMAX, MacSec, TLS/DTLS/SRTP, DSA/ECDSA, and RSA.
- Important symbols/configuration: many `PDBOPTS_*` and shift/mask constants plus packed structs such as `ipsec_encap_pdb`, `tls_block_encap_pdb`, `rsa_pub_pdb`, and `rsa_priv_f{1,2,3}_pdb`. The `SIZEOF_RSA_*_PDB` macros depend on `caam_ptr_sz`, so PDB size is runtime pointer-width-sensitive.
- Dependencies: `compat.h`, CAAM pointer-size globals, and protocol/descriptor constants.
- Integration role: ABI description layer used by descriptor emitters such as `pkc_desc.c` and likely offload paths not shown here.
- Risks: these structs encode hardware-facing layouts; alignment, endianness, and pointer-size assumptions matter. Flexible array members like `ip_hdr[]` require careful allocation by callers.
- Study notes: this file is a data-layout reference; actual descriptor sequencing lives elsewhere.

## `sources/bpf-next/drivers/crypto/caam/pkc_desc.c`
- Purpose: emits job descriptors for RSA public and private operations using the PDB structs from `pdb.h`.
- Important symbols: `init_rsa_pub_desc()`, `init_rsa_priv_f1_desc()`, `init_rsa_priv_f2_desc()`, and `init_rsa_priv_f3_desc()` each call `init_job_desc_pdb()`, append the PDB fields in order, then append the appropriate RSA protocol operation selector.
- Dependencies: `caampkc.h` for type declarations, `desc_constr.h`, and RSA PDB size/layout macros.
- Integration role: descriptor-construction helper layer for CAAM PKC operations; higher-level RSA code can fill a PDB and ask these helpers to build the actual job descriptor.
- Risks: these helpers assume the caller already prepared correct DMA addresses and scratch buffers, especially for form 2/3 temporary buffers. There is no local validation of key form consistency or buffer sizing.
- Study notes: this file is a clean example of how PDB structs become job descriptors with minimal extra logic.

## `sources/bpf-next/drivers/crypto/caam/qi.c`
- Purpose: CAAM Queue Interface backend for DPAA/QMan-based submission and completion. It manages per-CPU response FQs, per-context request FQs, congestion control, NAPI-driven dequeue, and a small slab cache for hot-path buffers.
- Important symbols: `caam_qi_enqueue()` builds a compound FD from `fd_sgt`, DMA-maps it, and enqueues to QMan with retry-on-`EBUSY`. `create_caam_req_fq()` and `alloc_rsp_fq_cpu()` bind FQs to CAAM/QMan channels. `caam_drv_ctx_init/update/rel()` manage shared-descriptor-backed QI contexts. `cgr_cb()` updates global congestion state. `caam_rsp_fq_dqrr_cb()` is the main completion path.
- Dependencies: QMan portal/FQ/CGR APIs, NAPI/netdev scaffolding, DMA/IOMMU translation, CAAM debugfs congestion hook, descriptor sizing helpers, and `caam_drv_private->domain` for IOVA-to-virt recovery.
- Integration role: alternative transport backend to `jr.c` for QI-capable platforms. Higher-level CAAM algorithm code can attach to `struct caam_drv_ctx` and submit frame-descriptor-based work instead of direct JR descriptors.
- Risks: completion recovers original request pointers by translating FD IOVA back to virtual addresses; that assumes valid IOMMU/domain mappings and durable request memory. `caam_qi_enqueue()` increments the context refcount before enqueue and decrements only on failure/completion, so lifecycle bugs would leak busy contexts. `caam_drv_ctx_update()` swaps request FQs live and relies on draining the old FQ correctly before killing it.
- Study notes: this file mixes CAAM semantics with QMan queueing mechanics. The main concepts to track are per-context request FQs, per-CPU response FQs, and the congestion group.

## `sources/bpf-next/drivers/crypto/caam/qi.h`
- Purpose: public API and data structures for CAAM/QI consumers.
- Important symbols/configuration: `CAAM_QI_MEMCACHE_SIZE`, global `caam_congested`, opaque-ish `struct caam_drv_ctx`, request struct `struct caam_drv_req`, callback type `caam_qi_cbk`, operation enum, and lifecycle calls `caam_drv_ctx_init`, `caam_qi_enqueue`, `caam_drv_ctx_update`, `caam_drv_ctx_rel`, plus cache helpers.
- Dependencies: QMan types, crypto alignment macros, descriptor limits via `MAX_SDLEN`, and common CAAM headers.
- Integration role: the caller-facing contract for algorithm modules that want to use the QI transport instead of direct JRs.
- Risks: comments describe `caam_drv_ctx_busy()` but the visible header only declares it without an implementation in this subset, so users must verify where it is defined. `struct caam_drv_req` contents must remain DMA-stable until callback completion.
- Study notes: the header comments are useful for understanding transport expectations even without the higher-level algorithm users shown here.
