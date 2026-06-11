## `sources/bpf-next/drivers/crypto/marvell/cesa/hash.c`
- Purpose: async hash/HMAC implementation for Marvell CESA, covering MD5, SHA1, SHA256 plus HMAC variants on top of the Linux `ahash` API.
- Important symbols: `mv_cesa_ahash_req_ops` wires request lifecycle; `mv_cesa_ahash_{update,final,finup}` drive streaming; `mv_cesa_ahash_{export,import}` serialize state; `mv_{md5,sha1,sha256}_alg` and `mv_ahmac_*_alg` register algorithms.
- Dependencies: Linux crypto core (`ahash`, HMAC helpers, digest constants), DMA/SG APIs, and many CESA helpers from `cesa.h` such as op-template mutation, TDMA chaining, engine selection, and SRAM transfers.
- Integration role: bridges Linux hash requests into either direct SRAM-fed execution or TDMA chains, handles fragment mode transitions, hardware state register programming, endian conversion, cache/padding buffers, and final result extraction.
- Risks: logic is very stateful around `cache_ptr`, `last_req`, and fragment mode; padding is partly hardware-assisted and partly software-generated depending on length limits; cleanup path order matters because DMA buffers, SG mappings, and cached tail bytes are all reused across updates.
- Study notes: the core split is “standard/SRAM path” vs “DMA/TDMA path”; HMAC setup is partly software precomputation of ipad/opad states, then normal hash flow continues with preloaded IVs.

## `sources/bpf-next/drivers/crypto/marvell/cesa/tdma.c`
- Purpose: reusable TDMA helper layer for CESA cipher/hash drivers.
- Important symbols: descriptor builders `mv_cesa_dma_add_{op,data_transfer,result_op,dummy_launch,dummy_end}`, execution hooks `mv_cesa_dma_step`, `mv_cesa_dma_prepare`, `mv_cesa_tdma_chain`, and completion walker `mv_cesa_tdma_process`.
- Dependencies: `cesa.h` types for request chains, engines, op contexts, and descriptor flags; Linux DMA pools and SG iteration.
- Integration role: owns descriptor allocation/freeing, SRAM-vs-memory address fixups per engine, SW/HW chain linking, and end-of-request detection so higher-level hash/cipher code can queue multi-step DMA programs.
- Risks: queue completion depends on descriptor flag conventions such as `CESA_TDMA_END_OF_REQ`, `BREAK_CHAIN`, and `SET_STATE`; any flag mismatch can misattribute completion or leak descriptors.
- Study notes: `mv_cesa_tdma_process()` is the key handoff from TDMA completion back into algorithm-specific `.process()` and `.complete()` callbacks; `mv_cesa_sg_copy()` is the non-DMA fallback SRAM copy primitive.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/Makefile`
- Purpose: build wiring for OcteonTX CPT PF and VF drivers.
- Important symbols: `obj-$(CONFIG_CRYPTO_DEV_OCTEONTX_CPT)`, `octeontx-cpt-objs`, `octeontx-cptvf-objs`.
- Dependencies: Kconfig symbol `CONFIG_CRYPTO_DEV_OCTEONTX_CPT`; object lists show PF code split into main/mailbox/ucode and VF code split into main/mailbox/request-manager/algorithms.
- Integration role: produces two modules, one PF-facing and one VF-facing, from a shared directory.
- Risks: object composition shows VF crypto algorithm registration lives in VF code, so build or link issues there affect actual crypto API exposure.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_common.h`
- Purpose: tiny shared header for PF/VF common enums and mailbox message format.
- Important symbols: PF/VF type enums, mailbox opcode enum `otx_cpt_mbox_opcode`, `struct otx_cpt_mbox`.
- Dependencies: Linux basic types/device headers only.
- Integration role: defines the PF<->VF control-plane protocol used by `*_mbox.c`.
- Risks: mailbox `msg`/`data` fields are raw `u64`; correctness depends on both sides interpreting opcode/data pairing identically.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_hw_types.h`
- Purpose: hardware register map and packed ABI definitions for OcteonTX CPT.
- Important symbols: PCI IDs, PF/VF BAR/register offset macros, completion/error enums, instruction/result unions `otx_cpt_inst_s` and `otx_cpt_res_s`, and many bitfield register unions for queue/interrupt programming.
- Dependencies: Linux integer types and endianness bitfield layout macros.
- Integration role: this is the binary contract between driver code and CPT hardware; PF/VF control paths and request manager both encode/decode these layouts.
- Risks: heavy use of endian-sensitive bitfields and documented alignment assumptions; any mismatch in host endianness handling or struct use would corrupt on-wire/on-device format.
- Study notes: `otx_cpt_inst_s` and `otx_cpt_res_s` are the most important ABI structures for request submission/completion.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf.h`
- Purpose: PF device-private definitions.
- Important symbols: `struct otx_cpt_device`, `otx_cpt_mbox_intr_handler()`, `otx_cpt_disable_all_cores()`.
- Dependencies: PCI/device types and engine-group metadata from `otx_cptpf_ucode.h`.
- Integration role: central PF state object shared across probe, mailbox, and microcode/engine-group management.
- Risks: PF state mixes MMIO base, SR-IOV accounting, and engine-group ownership, so teardown ordering is important.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_main.c`
- Purpose: PF PCI driver bring-up, interrupt registration, SR-IOV control, and teardown.
- Important symbols: `otx_cpt_probe/remove`, `otx_cpt_sriov_configure`, `otx_cpt_device_init`, mailbox IRQ registration helpers.
- Dependencies: PF common/header state, hardware register definitions, PCI/MSI-X/DMA APIs, and engine-group helpers from `otx_cptpf_ucode.c`.
- Integration role: initializes hardware, determines PF type from subsystem/BIST/core counts, exposes VFs, and locks engine-group config once SR-IOV is enabled.
- Risks: `otx_cpt_disable_all_cores()` is called in both init and remove, so any bug there affects device availability; PF type detection assumes one of AE or SE counts is zero; SR-IOV enable path auto-creates default engine groups.
- Study notes: this file is control-plane only; actual mailbox semantics and engine-group mechanics live elsewhere.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_mbox.c`
- Purpose: PF-side mailbox handler for VF configuration requests.
- Important symbols: `otx_cpt_mbox_intr_handler`, `otx_cpt_handle_mbox_intr`, `otx_cpt_cfg_qlen_for_vf`, `otx_cpt_bind_vq_to_grp`.
- Dependencies: mailbox opcode definitions, PF queue-control register union from `otx_cpt_hw_types.h`, and engine-group/microcode capability helpers.
- Integration role: translates VF requests into PF MMIO updates and engine-group bindings, then replies with ACK/NACK or data-bearing responses.
- Risks: VF-originated `QLEN`, priority, and group IDs are written directly into PF queue config after light validation; binding outcome depends on current engine-group microcode type.
- Study notes: `QBIND_GRP` is the key handshake that returns whether the VF is attached to SE or AE engines.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.c`
- Purpose: PF microcode loading, tar archive parsing, engine-group reservation/mirroring, sysfs control, and core attach/detach.
- Important symbols: `load_tar_archive`, `ucode_load`, `create_engine_group`, `delete_engine_group`, `otx_cpt_try_create_default_eng_grps`, `otx_cpt_init_eng_grps`, `otx_cpt_cleanup_eng_grps`.
- Dependencies: firmware loader, bitmap helpers, DMA-coherent allocation, engine-group structs from `otx_cptpf_ucode.h`, and PF MMIO register definitions.
- Integration role: owns the software model of engine groups and programs hardware registers for ucode base, group membership, and enabled cores.
- Risks: very stateful mirroring/reference-count logic; several paths depend on `eng_ref_cnt` and bitmap correctness; tar parsing trusts POSIX header fields after basic bounds checks; visible logic in `find_mirrored_eng_grp()` appears suspicious because it skips groups when `ucode[0].type` is nonzero, which may defeat intended mirroring.
- Study notes: sysfs `ucode_load` is the operator interface; default kernel-crypto groups are created from `cpt8x-mc.tar` on first VF enable attempt.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.h`
- Purpose: data-model header for PF microcode and engine-group management.
- Important symbols: ucode metadata structs, engine availability/reservation structs, mirroring metadata, `struct otx_cpt_eng_grps`, and exported management APIs.
- Dependencies: PCI/module headers plus low-level HW types.
- Integration role: defines persistent PF-side state for microcode images, engine allocation, sysfs attributes, and per-group bookkeeping.
- Risks: `OTX_CPT_MAX_ETYPES_PER_GRP` is set to `1`, so much of the implementation is effectively constrained to single-engine-type groups even though some code is written more generically.
- Study notes: `eng_ref_cnt[]` is the shared refcount array that protects physical engines from being disabled while reused.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf.h`
- Purpose: VF device-private definitions for command queues, pending queues, mailbox state, and MSI-X affinity.
- Important symbols: `struct otx_cptvf`, command queue structs, pending queue container, worker/tasklet structs, mailbox API prototypes.
- Dependencies: request-manager header plus common mailbox/type definitions.
- Integration role: central VF runtime state used by probe, request submission, IRQ handlers, and crypto algorithms.
- Risks: only one queue per VF is compiled in (`OTX_CPT_NUM_QS_PER_VF 1`), so scaling assumptions in some loops are future-proofing rather than current behavior.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.c`
- Purpose: Linux crypto API frontend for OcteonTX VF-backed symmetric crypto and AEAD.
- Important symbols: device tables `se_devices`/`ae_devices`, request builders `create_*_list`, submission path `cpt_enc_dec` and `cpt_aead_enc_dec`, algorithm arrays `otx_cpt_skciphers` and `otx_cpt_aeads`, registration helpers `otx_cpt_crypto_init/exit`.
- Dependencies: Linux skcipher/aead/shash APIs, request-manager submission API, VF state, and hardware opcode/context definitions from `otx_cptvf_algs.h`.
- Integration role: transforms kernel crypto requests into CPT request-manager SG jobs, performs software-side HMAC ipad/opad preparation where needed, and registers/unregisters algorithms once enough VFs are present.
- Risks: many code paths assume SG elements are directly `sg_virt()`-accessible; null-cipher AEAD does explicit software tag comparison; global algorithm registration is keyed off device-count coordination and reference counts, so hotplug ordering matters.
- Study notes: SE devices are the ones that expose kernel crypto algorithms here; AE devices are tracked but not used for algorithm registration in this file.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.h`
- Purpose: shared ABI and context definitions for VF crypto request construction.
- Important symbols: request type/major opcode/cipher/mac enums, `union otx_cpt_encr_ctrl`, `struct otx_cpt_fc_ctx`, request context `struct otx_cpt_req_ctx`, AEAD/skcipher context structs, crypto init/exit prototypes.
- Dependencies: crypto hash API and common mailbox types.
- Integration role: defines the software-to-firmware request context layout copied into CPT command buffers.
- Risks: these packed control words are firmware ABI; wrong field packing or endian conversion will break encryption/HMAC semantics.
- Study notes: `otx_cpt_fc_ctx` is the per-request context blob most frequently marshalled into hardware commands.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_main.c`
- Purpose: VF PCI driver probe/remove, queue allocation, worker/tasklet setup, IRQ handling, sysfs, and crypto algorithm bring-up.
- Important symbols: `otx_cptvf_probe/remove`, `cptvf_sw_init`, `cptvf_device_init`, misc/done IRQ handlers, sysfs attrs for VF type/group/coalescing.
- Dependencies: VF mailbox, request manager, algorithm layer, register unions from `otx_cpt_hw_types.h`, PCI/MSI-X/DMA APIs.
- Integration role: brings up the actual request-submitting VF, negotiates with PF, allocates circular instruction queues and pending queues, then registers crypto algorithms through `otx_cpt_crypto_init`.
- Risks: remove path only fully tears down after PF ACKs `VF_DOWN`; if PF is unresponsive, resources stay allocated; queue setup and MMIO programming assume one queue slot and fixed chunk semantics.
- Study notes: software completion runs in a tasklet scheduled from the DONE interrupt, not directly in hardirq context.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_mbox.c`
- Purpose: VF-side mailbox transport and synchronous wait-for-ACK helpers.
- Important symbols: `otx_cptvf_handle_mbox_intr`, `cptvf_send_msg_to_pf_timeout`, and exported send helpers for READY/QLEN/QBIND/VQ_PRIORITY/VF_UP/VF_DOWN.
- Dependencies: VF device state and common mailbox definitions.
- Integration role: encapsulates PF handshake during probe and runtime reconfiguration.
- Risks: timeout/poll model uses `msleep(10)` loops up to 2 seconds and shared boolean flags `pf_acked`/`pf_nacked`; no generation counter means correctness assumes strictly serialized mailbox use.
- Study notes: PF responses sometimes carry data in `mbx.data` rather than pure ACK/NACK, especially READY and QBIND_GRP.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.c`
- Purpose: low-level VF request manager that maps SG buffers, builds CPT instruction payloads, manages pending completion queues, and posts commands to hardware.
- Important symbols: `setup_sgio_list`, `process_request`, `otx_cpt_do_request`, `process_pending_queue`, `otx_cpt_post_process`, `cpt_fill_inst`, `cpt_send_cmd`.
- Dependencies: VF state, request-manager ABI header, hardware instruction/result layouts, Linux DMA mapping and timing primitives.
- Integration role: this is the submit/completion datapath between algorithm code and the VF MMIO queue.
- Risks: visible cleanup bug in `setup_sgio_components()` unmaps using `list[i]` inside a `for (j ...)` rollback loop, which likely unmaps the wrong DMA addresses after partial failure; pending queue backpressure uses callback-side `-EBUSY`/`-EINPROGRESS` signaling and is easy to misuse; completion timeout handling is polling-driven.
- Study notes: request submission writes an `otx_cpt_inst_s` into the circular command queue and rings the doorbell with one instruction count.

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.h`
- Purpose: shared request-manager ABI for VF submission/completion.
- Important symbols: SG count limits, request opcode/control unions, software command words, SG component format, pending queue structs, `struct otx_cpt_req_info`, `struct otx_cpt_info_buffer`, and `do_request_cleanup()`.
- Dependencies: crypto async request types, PCI/DMA types, hardware result/instruction types.
- Integration role: defines the in-memory software representation that `otx_cptvf_algs.c` fills and `otx_cptvf_reqmgr.c` consumes.
- Risks: fixed SG limits (`50` in, `50` out) are hard caps on request complexity; cleanup must match exactly how buffers were DMA-mapped.
- Study notes: `do_request_cleanup()` is the common unmap/free helper used after both success and failure paths.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/Makefile`
- Purpose: build wiring for OcteonTX2/CN10K CPT common, PF, and VF modules.
- Important symbols: `rvu_cptcommon.o`, `rvu_cptpf.o`, `rvu_cptvf.o` object lists and extra include path via `ccflags-y`.
- Dependencies: `CONFIG_CRYPTO_DEV_OCTEONTX2_CPT` and networking AF headers under `drivers/net/ethernet/marvell/octeontx2/af`.
- Integration role: shows OcteonTX2 driver split into shared hardware/common logic plus PF/VF modules, and that it reuses RVU mailbox infrastructure.
- Risks: include-path dependency on AF headers means crypto driver build is coupled to OcteonTX2 networking infrastructure.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.c`
- Purpose: CN10K-specific hardware operations, especially LMTST-based command submission and errata-related context handling.
- Important symbols: `cn10k_hw_ops` vs `otx2_hw_ops`, `cn10k_cpt_send_cmd`, `cn10k_cpt{pf,vf}_lmtst_init`, `cn10k_cpt_hw_ctx_{init,set,clear}`, `cn10k_cpt_ctx_flush`, `cptvf_hw_ops_get`.
- Dependencies: CN10K asm helpers, PF/VF/LF abstractions, common CPT ops interfaces, DMA allocation APIs.
- Integration role: swaps in CN10K-specific send/completion behavior when capability flags indicate LMTST support; also handles an AX errata path via synthetic HW context buffers.
- Risks: capability gating is central; wrong `cap_flag` selection changes submission mechanism entirely; errata helper sets bit 60 in `cptr_dma`, so callers must preserve that convention.
- Study notes: the performance-critical difference is LMTLINE copy plus `cn10k_lmt_flush()` instead of ordinary queue writes.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.h`
- Purpose: CN10K-specific declarations and tiny helpers for completion-code extraction and errata context layout.
- Important symbols: `union cn10k_cpt_hw_ctx`, `struct cn10k_cpt_errata_ctx`, inline `*_get_compcode()` helpers, exported init/flush APIs.
- Dependencies: common OcteonTX2 headers and PF/VF types.
- Integration role: formalizes the CN10K-specific ABI fragments consumed by `cn10k_cpt.c` and higher layers.
- Risks: completion-code extraction assumes the `union otx2_cpt_res_s` backing layout matches either CN10K or CN9K variant chosen by caller.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_common.h`
- Purpose: shared OcteonTX2/CN10K PF/VF definitions for capabilities, mailbox messages, helper MMIO accessors, and device-family tests.
- Important symbols: engine-type enum including `IE`, mailbox message IDs and payload structs, `union otx2_cpt_eng_caps`, helper MMIO wrappers `otx2_cpt_{read64,write64}`, feature probes like `is_dev_cn10ka_ax()` and `cpt_feature_sgv2()`.
- Dependencies: PCI/module/crypto/devlink plus OcteonTX2 AF mailbox headers `rvu.h` and `mbox.h`.
- Integration role: foundational header for control-plane messaging and hardware capability gating across PF/VF/common code.
- Risks: `otx2_cpt_set_hw_caps()` sets CN10K capability bits when `!is_dev_otx2(pdev)`, so callers must understand that “not OTX2” is being treated as newer hardware.
- Study notes: this generation adds richer PF<->VF mailbox messages than the older OcteonTX code and introduces inline IPsec-related config messages.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.c`
- Purpose: devlink integration for OcteonTX2 CPT PF, exposing engine-group management knobs and firmware version reporting.
- Important symbols: devlink params `egrp_create`, `egrp_delete`, `t106_mode`; `otx2_cpt_devlink_info_get`; `otx2_cpt_register_dl` and `otx2_cpt_unregister_dl`.
- Dependencies: devlink core plus PF engine-group helpers and AF register read/write helpers.
- Integration role: provides a supported management-plane interface instead of sysfs-only control, including firmware version visibility per engine type.
- Risks: `t106_mode` changes are blocked only when VFs or engine groups exist; correctness depends on external helpers `otx2_cpt_dl_custom_egrp_*()` not shown here.
- Study notes: firmware version reporting walks engine groups and publishes `fw.ae`, `fw.se`, and `fw.ie` if present.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.h`
- Purpose: small header for OcteonTX2 CPT devlink wrapper state and registration APIs.
- Important symbols: `struct otx2_cpt_devlink`, `otx2_cpt_register_dl()`, `otx2_cpt_unregister_dl()`.
- Dependencies: common PF/common headers and devlink type.
- Integration role: connects PF driver state to devlink lifetime management.
- Risks: minimal by itself; mainly a glue header around ownership of `struct devlink *`.
