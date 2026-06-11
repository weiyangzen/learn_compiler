## `sources/bpf-next/drivers/crypto/caam/regs.h`
- Purpose: hardware-facing CAAM register/descriptor ABI header. It defines endian-aware MMIO helpers, DMA address conversion helpers, job-ring entry accessors, and the packed register maps for controller, job ring, assurance, queue interface, and DECO blocks.
- Important symbols/config: `caam_little_end`, `caam_imx`, `caam_ptr_sz` gate almost every accessor; `wr_reg32/64`, `rd_reg32/64`, `cpu_to_caam_dma*`, `jr_outentry_*`, `jr_inpentry_set` are the core software/hardware translation points. The many `struct` layouts and `#define` bitfields are ABI-sensitive and match specific CAAM eras/features.
- Dependencies/integration/risk: depends on Linux MMIO and endian helpers; downstream CAAM driver code must use these helpers rather than raw loads/stores or ring parsing breaks on LE/BE and 32/64-bit DMA variants. Main risk is silent corruption from wrong global mode setup or from treating these packed structures as portable C structs instead of exact wire/register layout.

## `sources/bpf-next/drivers/crypto/caam/sg_sw_qm.h`
- Purpose: converts Linux `scatterlist` segments into legacy QMan `qm_sg_entry` format for CAAM/QMan integration.
- Important symbols/config: `__dma_to_qm_sg`, `dma_to_qm_sg_one{,_last,_ext,_last_ext}`, `sg_to_qm_sg`, and `sg_to_qm_sg_last`; offsets are masked with `QM_SG_OFF_MASK`, lengths/final bits are written with QMan helpers.
- Dependencies/integration/risk: depends on `<soc/fsl/qman.h>` and pre-mapped DMA scatterlists. Risks are implicit assumptions that `sg` has enough mapped entries for `len`, and that callers understand `sg_to_qm_sg()` intentionally does not set the final bit.

## `sources/bpf-next/drivers/crypto/caam/sg_sw_qm2.h`
- Purpose: DPAA2 variant of the QMan scatter-gather conversion helpers.
- Important symbols/config: `dma_to_qm_sg_one`, `sg_to_qm_sg`, `sg_to_qm_sg_last`; uses `dpaa2_sg_set_*` helpers to populate address, format, length, BPID, offset, and final flag.
- Dependencies/integration/risk: depends on `<soc/fsl/dpaa2-fd.h>` and DMA-mapped scatterlists. Semantics mirror `sg_sw_qm.h`, so study both together when tracing CAAM support across DPAA generations.

## `sources/bpf-next/drivers/crypto/caam/sg_sw_sec4.h`
- Purpose: SEC4 scatter-gather abstraction that can emit native SEC4 entries or reuse DPAA2 SG entries when `caam_dpaa2` is active.
- Important symbols/config: `struct sec4_sg_entry`, `dma_to_sec4_sg_one`, `sg_to_sec4_sg`, `sg_to_sec4_set_last`, `sg_to_sec4_sg_last`; native mode uses `cpu_to_caam_dma64/cpu_to_caam32`, DPAA2 mode delegates to `sg_sw_qm2.h`.
- Dependencies/integration/risk: depends on `ctrl.h`, `regs.h`, and DPAA2 helpers; the struct is effectively type-punned to `struct dpaa2_sg_entry` in DPAA2 mode, so ABI/layout compatibility is critical. `print_hex_dump_debug()` makes this path easier to debug but also shows it is performance-sensitive low-level glue.

## `sources/bpf-next/drivers/crypto/cavium/Makefile`
- Purpose: top-level build switch for Cavium crypto drivers.
- Important symbols/config: `obj-$(CONFIG_CRYPTO_DEV_CPT) += cpt/` and `obj-$(CONFIG_CRYPTO_DEV_NITROX) += nitrox/`.
- Integration/study notes: this is the branch point between the older Thunder CPT driver family and the NITROX family; Kconfig selects decide which subtree is entered.

## `sources/bpf-next/drivers/crypto/cavium/cpt/Kconfig`
- Purpose: Kconfig definitions for Cavium CPT support.
- Important symbols/config: hidden umbrella `CRYPTO_DEV_CPT`, user-visible `CAVIUM_CPT`, dependencies on `ARCH_THUNDER || COMPILE_TEST`, `PCI_MSI`, and `64BIT`, and `select CRYPTO_DEV_CPT`.
- Integration/risk: this splits feature enablement from generic build plumbing. The 64-bit and MSI dependency matches the code’s extensive `readq/writeq`, DMA, and MSI-X assumptions.

## `sources/bpf-next/drivers/crypto/cavium/cpt/Makefile`
- Purpose: build composition for CPT PF and VF drivers.
- Important symbols/config: `obj-$(CONFIG_CAVIUM_CPT) += cptpf.o cptvf.o`; PF object aggregates `cptpf_main.o cptpf_mbox.o`, VF aggregates `cptvf_main.o cptvf_reqmanager.o cptvf_mbox.o cptvf_algs.o`.
- Integration/study notes: the split maps directly to SR-IOV PF/VF roles; mailbox and request-manager code are separate compilation units on both sides.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cpt_common.h`
- Purpose: shared CPT constants, register address macros, mailbox definitions, and raw CSR accessors.
- Important symbols/config: PCI device IDs, feature flags (`CPT_FLAG_*`), mailbox opcodes/timeouts, PF/VF register offset macros, `enum vftype`, `enum cpt_mbox_opcode`, `struct cpt_mbox`, and `cpt_{read,write}_csr64`.
- Dependencies/integration/risk: includes PCI and byteorder headers plus `cpt_hw_types.h`, which also includes this header, so the include guards intentionally break the cycle. Register macros encode large sparse BAR layouts; any wrong `(a,b,c)` usage will hit unrelated hardware state.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cpt_hw_types.h`
- Purpose: register/descriptor ABI definitions for Thunder CPT instructions, results, and control/status CSRs.
- Important symbols/config: `union cpt_inst_s`, `union cpt_res_s`, and many union overlays for PF/VF queue registers (`cptx_pf_qx_ctl`, `cptx_vqx_*`). All use endian-conditional bitfields to match hardware word layout.
- Dependencies/integration/risk: consumed by both PF and VF code to program queues and parse completions. Main risk is bitfield ABI fragility: correctness depends on compiler/kernel bitfield conventions and the `__BIG_ENDIAN_BITFIELD` selection matching actual instruction/result memory format.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf.h`
- Purpose: PF-side device model and microcode bookkeeping.
- Important symbols/config: core/group limits (`CPT_MAX_*`), `struct microcode`, `struct cpt_vf_info`, `struct cpt_device`, and `cpt_mbox_intr_handler()` prototype.
- Integration/study notes: `struct cpt_device` is the PF hub for PCI BAR access, VF state, and loaded microcode groups; `next_mc_idx` and `next_group` are key to understanding later PF init logic.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_main.c`
- Purpose: PF PCI driver, hardware bring-up, firmware loading, group/core assignment, SR-IOV enablement, and PF interrupt setup.
- Important symbols/config: `cpt_disable_cores`, `cpt_enable_cores`, `cpt_configure_group`, firmware path loader `cpt_ucode_load_fw`, `do_cpt_init`, `cpt_device_init`, `cpt_register_interrupts`, `cpt_sriov_init`, and the PCI `probe/remove/shutdown`.
- Dependencies/integration/risk: depends on CSR unions/macros from shared headers and Linux firmware/DMA/PCI APIs. Risks visible in this file: `cpt_device_init()` return is ignored in `probe`, `GENMASK(mcode->num_cores, 0)` appears off-by-one for “number of cores”, microcode byte-swapping does both 64-bit and then 16-bit transforms in place, and resource teardown paths do not unload microcode on probe failure after firmware load.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_mbox.c`
- Purpose: PF-side VF mailbox protocol handling and per-VF queue/group configuration.
- Important symbols/config: `cpt_send_msg_to_vf`, `cpt_mbox_send_ack`, `cpt_cfg_qlen_for_vf`, `cpt_cfg_vq_priority`, `cpt_bind_vq_to_grp`, `cpt_handle_mbox_intr`, and exported `cpt_mbox_intr_handler`.
- Dependencies/integration/risk: tightly coupled to PF queue register format (`cptx_pf_qx_ctl`) and `struct cpt_vf_info`. The protocol is simple and synchronous; invalid VF requests mostly log and continue, so PF robustness depends on VFs behaving correctly.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf.h`
- Purpose: VF-side state definitions for queueing, pending completions, mailbox state, and crypto request plumbing.
- Important symbols/config: default queue sizing/timeouts, interrupt bit masks, `struct command_chunk`, `command_queue`, `pending_entry`, `pending_queue`, `struct cpt_vf`, and function prototypes for mailbox, request, and algorithm layers.
- Integration/risk: this is the central VF software model used by `cptvf_main.c`, `cptvf_reqmanager.c`, and `cptvf_algs.c`. The design is effectively single-queue (`CPT_NUM_QS_PER_VF 1`) even though many helpers are written as if multiple queues might exist.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.c`
- Purpose: Linux crypto API front-end for CPT VF symmetric ciphers, building firmware contexts and scatter-gather request descriptors.
- Important symbols/config: `cvm_callback`, `create_ctx_hdr`, `create_input_list`, `create_output_list`, `cvm_enc_dec`, key setup helpers for AES/DES3/XTS, and the `skcipher_alg` table.
- Dependencies/integration/risk: depends on `cptvf_do_request()` from the request manager and context structs from `cptvf_algs.h`. Risks: `sg_virt()` assumes CPU-mappable scatterlist segments, `dev_handle.cdev[smp_processor_id()]` couples request routing to CPU index, and algorithm registration waits until `dev_count == 3`, which means registration happens only when the fourth device is added.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.h`
- Purpose: algorithm-side request/context definitions for CPT “flexi crypto” style commands.
- Important symbols/config: opcode/key constants, `DMA_MODE_FLAG`, cipher/key enums, `union encr_ctrl`, `struct fc_context`, `struct cvm_*_ctx`, `struct cvm_req_ctx`, and `cptvf_do_request()` prototype.
- Integration/study notes: this bridges Linux crypto requests to the low-level request-manager format. The endian-sensitive `union encr_ctrl` is the core command ABI field to study when decoding hardware request semantics.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_main.c`
- Purpose: VF PCI driver, queue/software resource allocation, MSI-X setup, PF handshake, queue programming, and algorithm registration.
- Important symbols/config: worker/tasklet scaffolding, `alloc/init/cleanup_*_queues`, register writers like `cptvf_write_vq_*`, misc/done interrupt handlers, `cptvf_device_init`, and the VF `probe/remove/shutdown`.
- Dependencies/integration/risk: integrates mailbox, request manager, and algorithms. Risks: `free_pending_queues()` returns after freeing the first queue, which is harmless with `CPT_NUM_QS_PER_VF == 1` but wrong for scaling; `remove()` only performs full cleanup if PF acknowledges `VF_DOWN`; and several error paths free the misc IRQ but not all resources allocated later.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_mbox.c`
- Purpose: VF-side mailbox client for PF coordination.
- Important symbols/config: `cptvf_send_msg_to_pf`, `cptvf_handle_mbox_intr`, `cptvf_send_msg_to_pf_timeout`, and the exported helpers `cptvf_check_pf_ready`, `cptvf_send_vq_size_msg`, `cptvf_send_vf_to_grp_msg`, `cptvf_send_vf_priority_msg`, `cptvf_send_vf_up/down`.
- Dependencies/integration/risk: relies on PF interrupts being enabled and processed quickly; state is tracked with simple `pf_acked/pf_nacked` booleans plus polling sleeps. There is no locking around mailbox state, so the protocol assumes serialized mailbox use.

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_reqmanager.c`
- Purpose: VF request submission/completion engine. It maps buffers, builds SG IO lists, allocates pending slots, emits `cpt_inst_s` commands, and reaps completions.
- Important symbols/config: `setup_sgio_components`, `setup_sgio_list`, `send_cpt_command`, `process_pending_queue`, `process_request`, `vq_post_process`, and `cptvf_do_request`.
- Dependencies/integration/risk: depends on `request_manager.h`, the VF queue model, and `cpt_hw_types.h`. Visible bugs/risks: the SG cleanup loop unmaps `list[i]` instead of `list[j]`, completion processing frees request state before invoking the callback path that depends on copied status, and queue advancement/backpressure logic is tuned for one queue and one pending ring shape.

## `sources/bpf-next/drivers/crypto/cavium/cpt/request_manager.h`
- Purpose: shared request-manager ABI for VF request/control words, SG component layout, completion tracking, and VQ command words.
- Important symbols/config: `union ctrl_info`, `union opcode_info`, `struct cpt_request_info`, `struct sglist_component`, `struct cpt_info_buffer`, `union vq_cmd_word{0,3}`, and `struct cpt_vq_command`.
- Integration/study notes: this is the software-side packet format consumed by `cptvf_reqmanager.c`. Constants like `MAX_SG_IN_CNT`, `MAX_SG_OUT_CNT`, and `PENDING_THOLD` explain later size checks and queue pressure behavior.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/Kconfig`
- Purpose: Kconfig for NITROX PF driver support.
- Important symbols/config: hidden umbrella `CRYPTO_DEV_NITROX`, visible `CRYPTO_DEV_NITROX_CNN55XX`, and selected deps `CRYPTO_SKCIPHER`, `CRYPTO_AES`, `CRYPTO_LIB_DES`, `FW_LOADER`; user dependency is `PCI_MSI && 64BIT`.
- Integration/study notes: unlike CPT, this driver explicitly selects crypto primitives and firmware loader support because firmware-backed offload is integral to bring-up.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/Makefile`
- Purpose: object composition for the NITROX PF module `n5pf`.
- Important symbols/config: fixed object list for main/isr/lib/hal/request/algs/mailbox/skcipher/aead, with optional `nitrox_sriov.o` and `nitrox_debugfs.o`.
- Integration/study notes: the directory is organized around device services (`hal`, `isr`, `lib`) and crypto front-ends (`skcipher`, `aead`), with SR-IOV/debugfs kept optional.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_aead.c`
- Purpose: AEAD front-end for NITROX, currently implementing `gcm(aes)` and `rfc4106(gcm(aes))`.
- Important symbols/config: GCM parameter packing via `union gph_p3`, context setup (`nitrox_aes_gcm_setkey`, `nitrox_aead_setauthsize`), request building (`nitrox_set_creq`, `alloc_{src,dst}_sglist`), callbacks, init/exit, and the `aead_alg` registration table.
- Dependencies/integration/risk: depends on `nitrox_dev.h`, `nitrox_common.h`, and opaque request/context types from `nitrox_req.h`. Risks: direct writes to `aead->authsize`, mixed use of `*_ctx()` and `*_ctx_dma()` helpers, and `crypto_aead_set_reqsize()` appears to add `sizeof(struct aead_request)` into the request context size, which is unusual.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_algs.c`
- Purpose: thin registration wrapper for NITROX crypto algorithms.
- Important symbols/config: `nitrox_crypto_register()` registers skciphers then AEADs with rollback on failure; `nitrox_crypto_unregister()` unregisters in reverse order.
- Integration/study notes: this is glue only, but it centralizes driver-visible algorithm lifecycle and is the entry point to inspect when tracing module bring-up.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_common.h`
- Purpose: shared prototype hub for NITROX crypto, context allocation, request submission, and common SW resource setup.
- Important symbols/config: registration APIs, context pool APIs, device ref helpers, `nitrox_process_se_request`, tasklet/work handlers, and common SW init/cleanup.
- Integration/study notes: this header is the dependency seam between hardware/queue code and crypto front-ends; most interesting behavior is implemented elsewhere.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_csr.h`
- Purpose: exhaustive NITROX CSR offset map plus union overlays for many hardware registers.
- Important symbols/config: block-wide address macros for EMU/UCD/AQM/NPS/POM/BMI/EFL/BMO/LBC/PEM, and many endian-conditional unions such as `aqmq_*`, `nps_pkt_*`, `emu_*`, `lbc_*`, `rst_boot`, `fus_dat1`.
- Dependencies/integration/risk: consumed heavily by `nitrox_hal.c` and `nitrox_isr.c`. This is highly ABI-sensitive; wrong bitfield interpretation or stale offsets would misconfigure the device globally, so it should be read as hardware specification encoded in C.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_debugfs.c`
- Purpose: debugfs reporting for firmware versions, device identity, and request statistics.
- Important symbols/config: `firmware_show`, `device_show`, `stats_show`, and `nitrox_debugfs_{init,exit}`.
- Dependencies/integration/risk: depends on `struct nitrox_device` hardware/stats fields. Risk: `debugfs_create_dir(KBUILD_MODNAME, NULL)` is not per-device, so multiple devices would contend for one top-level directory name.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_debugfs.h`
- Purpose: conditional debugfs interface wrapper.
- Important symbols/config: real prototypes under `CONFIG_DEBUG_FS`, no-op inline stubs otherwise.
- Integration/study notes: standard kernel pattern; callers can invoke debugfs helpers unconditionally.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_dev.h`
- Purpose: core NITROX device model, queue model, SR-IOV state, stats, hardware info, and raw CSR helpers.
- Important symbols/config: `struct nitrox_cmdq`, `nitrox_hw`, `nitrox_q_vector`, `nitrox_vfdev`, `nitrox_iov`, `nitrox_device`, and helpers `nitrox_{read,write}_csr`, `nitrox_ready`, `nitrox_vfdev_ready`.
- Dependencies/integration/risk: this is the central shared type header for the whole NITROX subtree. Study queue fields like `response_head`, `backlog_head`, and `dbell_csr_addr/compl_cnt_csr_addr` before reading request or ISR code.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.c`
- Purpose: hardware bring-up/configuration sequences for EMU, packet rings/ports, AQM, NPS, POM, RNG, EFL, BMI/BMO, LBC, PF/VF mode, and hardware info discovery.
- Important symbols/config: `nitrox_config_*` family, reset/enable helpers for rings/ports, `invalidate_lbc`, `config_nps_core_vfcfg_mode`, `nitrox_get_hwinfo`, and PF↔VF mailbox interrupt enable helpers.
- Dependencies/integration/risk: depends on the CSR unions/macros and `nitrox_device` queue/hardware state. Risks: many polling loops ignore timeout exhaustion beyond falling through, part-name synthesis only covers a few core-count combinations, and these routines assume PF-mode ownership of global device state.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.h`
- Purpose: public interface for HAL/configuration routines.
- Important symbols/config: prototypes for all `nitrox_config_*`, ring enable, LBC invalidation, mode switch, HW info, and mailbox interrupt helpers.
- Integration/study notes: use this as the map of HAL entry points; implementation detail lives entirely in `nitrox_hal.c`.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.c`
- Purpose: MSI-X interrupt registration and top-half handling for packet solicit completions, core error/status interrupts, and PF↔VF mailbox events.
- Important symbols/config: `nps_pkt_slc_isr`, `nps_core_int_isr`, the various `clear_*_err_intr` helpers, `nitrox_{register,unregister}_interrupts`, and SR-IOV interrupt registration variants.
- Dependencies/integration/risk: depends on HAL recovery helpers, mailbox handler, and tasklet callbacks from common/request code. Risks: only packet-ring vectors are actually requested despite comments about AQM/ZQM vectors, `nps_core_int_tasklet()` is effectively a stub, and SR-IOV path uses the older `pci_enable_msix_exact` style API with a misspelled exported symbol name (`interupts`).

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.h`
- Purpose: interrupt/SR-IOV interface header for NITROX.
- Important symbols/config: PF and SR-IOV interrupt registration prototypes plus conditional `nitrox_sriov_configure()` stub under `CONFIG_PCI_IOV`.
- Integration/study notes: small header, but it defines the call boundary between main device lifecycle code and interrupt/SR-IOV support.

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_lib.c`
- Purpose: common software resource allocator for NITROX queues and crypto context DMA pools.
- Important symbols/config: `nitrox_cmdq_init/cleanup`, `nitrox_alloc_{pktin,aqm}_queues`, `create/destroy_crypto_dma_pool`, `crypto_alloc_context`, `crypto_free_context`, and `nitrox_common_sw_{init,cleanup}`.
- Dependencies/integration/risk: depends on queue types from `nitrox_dev.h`, request types from `nitrox_req.h`, and CSR address macros for queue register binding. Visible risk: `nitrox_common_sw_init()` continues into AQM allocation even if packet-input allocation failed, so its error flow is not strictly staged.
