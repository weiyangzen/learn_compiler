## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cn9k.h`
- Purpose: CN9K/CN93 VF register map for Octeon EP Rx/Tx rings and mailbox; all content is preprocessor-only, centered on base offsets plus per-ring address macros using `CN93_VF_RING_OFFSET`.
- Important symbols: config-space offsets (`CN93_VF_CONFIG_*`), input queue registers (`CN93_VF_SDP_R_IN_*`), output queue registers (`CN93_VF_SDP_R_OUT_*`), mailbox registers, and control/status bit definitions like `CN93_VF_R_IN_CTL_*` and `CN93_VF_R_OUT_CTL_*`.
- Dependencies/integration/risk: depends on kernel bit helpers like `BIT_ULL`; intended for low-level hw setup code that programs BAR-mapped VF CSRs. Risks are entirely correctness-of-constants: wrong offsets or bit positions would silently misprogram hardware, and there is no type safety or compile-time validation beyond macro expansion.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cnxk.h`
- Purpose: newer CNXK VF register definitions for the same Octeon EP queue/mailbox model, structurally parallel to the CN9K header.
- Important symbols/config: same register families as CN9K, plus CNXK-only additions visible here: `CNXK_VF_SDP_R_ERR_TYPE_START`/`CNXK_VF_SDP_R_ERR_TYPE(ring)` and `CNXK_VF_SDP_R_OUT_WMARK_START`/`CNXK_VF_SDP_R_OUT_WMARK(ring)`. Bit definitions use literal shifts or `BIT_ULL`.
- Dependencies/integration/risk: consumed by generation-specific queue-register setup paths. Main study point is delta vs CN9K: CNXK exposes more error/watermark control, so callers must not assume the two maps are interchangeable even though most offsets match.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.c`
- Purpose: VF receive-queue lifecycle and NAPI data path: queue setup/teardown, initial buffer population, refill, doorbell init, hardware packet-count polling, and skb construction from DMA pages.
- Important symbols/flow: `octep_vf_setup_oq*`, `octep_vf_free_oq*`, `octep_vf_oq_fill_ring_buffers`, `octep_vf_oq_refill`, `octep_vf_oq_check_hw_for_pkts`, `__octep_vf_oq_process_rx`, `octep_vf_oq_process_rx`. Rx length comes from `struct octep_vf_oq_resp_hw`, optional extended metadata from `struct octep_vf_oq_resp_hw_ext`, and checksum offload is applied via `OCTEP_VF_RX_CSUM_VERIFIED`.
- Dependencies/integration/risk: depends on queue geometry from `octep_vf_config.h`, device/hw ops from `octep_vf_main.h`, Linux DMA/page/NAPI/SKB APIs, and MMIO queue registers already mapped into `pkts_sent_reg`/`pkts_credit_reg`. Risks: partial refill/allocation failures leave throughput degraded but not fatal; multi-buffer receive handling is subtle; packet counter rollover/reset logic is hardware-coupled; correctness relies on matching firmware header format and `fw_info.rx_ol_flags`.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.h`
- Purpose: type/layout definitions for VF output queues, receive descriptors, hardware response headers, Rx offload flags, per-queue stats, and the in-memory `struct octep_vf_oq`.
- Important symbols: `struct octep_vf_oq_desc_hw` is a fixed 16-byte DMA descriptor; `struct octep_vf_oq_resp_hw`/`_ext` define the hardware-written per-buffer prefix; `struct octep_vf_rx_buffer` tracks `page` plus decoded length; `struct octep_vf_oq` carries ring indices, mapped registers, DMA ring pointers, refill accounting, and sizes.
- Dependencies/integration/risk: shared by queue setup and Rx fast path; depends on kernel DMA/page/network types and `static_assert` size checks to preserve ABI with hardware. Study notes: the header documents exactly where firmware metadata sits in the DMA buffer, and `max_single_buffer_size` in the C path is derived from these struct sizes.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.c`
- Purpose: VF transmit-queue resource management and completion cleanup, not packet formatting/submission itself. It allocates IQ descriptor rings/SGL memory, tracks pending skbs, processes hardware completions, and frees pending DMA mappings on shutdown.
- Important symbols/flow: `octep_vf_setup_iq*`, `octep_vf_free_iq*`, `octep_vf_iq_process_completions`, `octep_vf_iq_free_pending`, `octep_vf_clean_iqs`. Completion handling distinguishes linear vs gather skb paths and updates queue/network wakeup state with `netif_subqueue_completed_wake`.
- Dependencies/integration/risk: depends on config macros for ring sizes and thresholds, `hw_ops.update_iq_read_idx/setup_iq_regs`, coherent DMA allocation for descriptors/SGLs, and per-descriptor metadata from `octep_vf_tx.h`. Risks: SG unmap indexing is format-sensitive; completion accounting must stay aligned with producer-side descriptor population from code not shown here.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.h`
- Purpose: transmit-side ABI/types: hardware SG layout, software Tx buffer tracking, queue state/stat structs, instruction header bitfields, offload flags, metadata header, and 64-byte hardware Tx descriptor format.
- Important symbols: `struct octep_vf_tx_sglist_desc` packs four lengths plus four DMA pointers; `OCTEP_VF_SGLIST_ENTRIES_PER_PKT` sizes per-packet SG storage; `struct octep_vf_iq` holds ring indices/registers/state; `struct octep_vf_instr_hdr`, `struct tx_mdata`, and `struct octep_vf_tx_desc_hw` define what hardware consumes.
- Dependencies/integration/risk: used by Tx producer/completion code and must exactly match device expectations; `static_assert`s protect structure sizes but not bitfield endianness/layout subtleties. Study note: `fsz`, `gsz`, and `gather` are the key instruction-header fields to trace in any send path.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Kconfig`
- Purpose: kernel config entry point for Marvell RVU/OcteonTX2 AF, PF, VF, and e-switch drivers.
- Important configuration: `OCTEONTX2_AF` selects mailbox and devlink support and gates most of the subsystem; `NDC_DIS_DYNAMIC_CACHING` is an AF-only tuning/debug option; `OCTEONTX2_PF` pulls in `PAGE_POOL`, `DIMLIB`, optional `CRYPTO_LIB_AES`; `OCTEONTX2_VF` depends on PF being enabled; `RVU_ESWITCH` depends on PF and defaults to module.
- Dependencies/integration/risk: build enablement is architecture- and PCI-gated, with `PTP_1588_CLOCK_OPTIONAL` dependency on AF/PF. Study note: VF support is intentionally subordinate to PF/AF, matching the mailbox/resource-manager architecture visible in the AF sources.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Makefile`
- Purpose: top-level build wiring for the OcteonTX2 driver subtree.
- Important symbols/config: `CONFIG_OCTEONTX2_MBOX` and `CONFIG_OCTEONTX2_AF` both pull in `af/`; `CONFIG_OCTEONTX2_PF` pulls in `nic/`.
- Dependencies/integration/risk: AF mailbox objects are split so the `af/` directory can build minimal mailbox support or the full AF manager. Risk is build-graph coupling: the same directory serves two configs with different object lists.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/Makefile`
- Purpose: object composition for the AF/admin-function subdirectory.
- Important symbols/config: `rvu_mbox-y := mbox.o rvu_trace.o`; `rvu_af-y` aggregates the large AF stack, including CGX, NPA/NIX/NPC, devlink, SDP, switch/rep, MCS, and CN20K-specific objects (`cn20k/mbox_init.o`, `cn20k/nix.o`, `cn20k/debugfs.o`, `cn20k/npa.o`, `cn20k/npc.o`).
- Dependencies/integration/risk: `ccflags-y += -I$(src)` makes local headers visible across the directory. Study note: this file is the quickest map of AF subsystem decomposition and where CN20K support plugs into the generic RVU core.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.c`
- Purpose: large PCI driver and service layer for CGX/RPM MAC blocks: probe/remove, LMAC discovery, firmware-command transport, link events, MAC address filter management, pause/PFC/PTP controls, stats, and link mode/FEC operations.
- Important symbols/flow: global `cgx_list`; device detection via `cgx_id_table` and `is_dev_rpm`; register helpers `cgx_read/write`; firmware path `cgx_fwi_cmd_send`/`cgx_fwi_cmd_generic`/interrupt handler; LMAC management via `cgx_lmac_*`; ops table `cgx_mac_ops`; probe path sets `mac_ops`, maps BAR, allocates MSI-X, initializes workqueue, features, and LMACs.
- Dependencies/integration/risk: deeply coupled to `cgx.h`, `cgx_fw_if.h`, `rvu.h`, `rpm.h`, bitmap/xarray/irq/workqueue/kernel net helpers, and platform-specific `mac_ops`. Risks: high hardware/firmware coupling, concurrency around command completion and link events, many silent register-side state transitions, and some functions assume valid `cgx`/`lmac` after minimal checks.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.h`
- Purpose: CGX public header exposing register offsets/bitfields, LMAC type enums, event callback ABI, and exported CGX service APIs used by the wider RVU stack.
- Important symbols: CSR macros (`CGXX_CMRX_CFG`, `CGXX_SMUX_*`, `CGX_COMMAND_REG`, `CGX_EVENT_REG`, reset bits, DMAC filter bits), `enum LMAC_TYPE`, `struct cgx_link_event`, `struct cgx_event_cb`, and many external helper declarations.
- Dependencies/integration/risk: includes `mbox.h`, `cgx_fw_if.h`, and `rpm.h`, so it sits at the interface between firmware protocol, MAC register programming, and AF consumers. Study note: many register macros depend on a visible `mac_ops` identifier in calling scope, which is convenient but easy to misuse.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx_fw_if.h`
- Purpose: firmware-command/event protocol definition for CGX: versioning, command/event IDs, status/error enums, speed/mode enums, bitfield layouts for command and response scratch registers, and helper macro `FIELD_SET`.
- Important symbols/config: `CGX_FIRMWARE_MAJOR_VER/MINOR_VER`, `enum cgx_cmd_id`, `enum cgx_evt_id/type`, `enum cgx_error_type`, `enum cgx_link_speed`, `enum CGX_MODE_`, plus response/command bit masks like `RESP_LINKSTAT_*`, `CMDREG_ID`, `CMDMODECHANGE_*`, `LINKCFG_TIMEOUT`.
- Dependencies/integration/risk: consumed directly by `cgx.c` when encoding firmware requests and decoding interrupt-delivered responses. This file is effectively an ABI contract; version mismatch or bitfield drift would break link control even if code still compiles.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/api.h`
- Purpose: small CN20K-specific AF API header for mailbox-region handling and interrupt setup.
- Important symbols: `struct ng_rvu` extends `struct rvu` state with `mbox_ops` and qmem-backed PF/VF mailbox regions; function prototypes cover mailbox init, region lookup, interrupt registration, enable/disable, and `cn20k_mbox_setup`.
- Dependencies/integration/risk: depends on generic `rvu.h` and is the handshake layer between CN20K-specialized implementations and the common AF core. Study note: the `ng_rvu` attachment shows CN20K support is layered onto, not replacing, the generic RVU structure.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.c`
- Purpose: CN20K debugfs helpers for inspecting NPC MCAM/subbank layout and pretty-printing CN20K NIX/NPA hardware contexts.
- Important symbols/flow: `npc_mcam_layout_show`, `npc_mcam_default_show`, `npc_vidx2idx_map_show`, `npc_idx2vidx_map_show`, `npc_defrag_show`; `npc_cn20k_debugfs_init/deinit`; context dump helpers `print_nix_cn20k_sq_ctx`, `print_nix_cn20k_cq_ctx`, `print_npa_cn20k_aura_ctx`, `print_npa_cn20k_pool_ctx`.
- Dependencies/integration/risk: uses `seq_file`, `debugfs`, `xarray`, NPC-private structs from `struct.h`/`cn20k/npc.h`, and `rvu->rvu_dbg.npc` as the parent directory. Risks are mostly observability-side: large dumps, lock ordering sensitivity, and debug-only exposure of internal indices/state.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.h`
- Purpose: declarations for the CN20K debugfs init/deinit hooks and context pretty-printers.
- Important symbols: prototypes for NPC debugfs lifecycle and the four `print_*_ctx` helpers; includes `struct.h` and `../mbox.h` for response/context types.
- Dependencies/integration/risk: thin interface consumed by other AF debug code. Minor note: header guard is spelled `DEBUFS_H`, which is harmless but easy to misread.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/mbox_init.c`
- Purpose: CN20K-specific mailbox interrupt handling, mailbox-memory allocation/programming, AF<->PF and PF<->VF interrupt enable/disable, and a CN20K-only helper for CINT/QINT context memory on non-OTX2/non-CN20K fallbacks.
- Important symbols/flow: interrupt handlers `cn20k_afvf_mbox_intr_handler` and `cn20k_mbox_pf_common_intr_handler`; registration helpers `cn20k_register_afvf_mbox_intr`/`cn20k_register_afpf_mbox_intr`; memory path `rvu_alloc_mbox_memory`, `cn20k_rvu_mbox_init`, `cn20k_free_mbox_memory`; enable/disable helpers for PF/VF interrupt masks.
- Dependencies/integration/risk: depends on RVU register accessors/macros, `qmem`, generic workqueue handlers (`rvu_queue_work`), IRQ naming arrays, and `ng_rvu->rvu_mbox_ops`. Risks: interrupt-vector bookkeeping is dense and hardware-specific; mailbox memory uses shared contiguous regions whose sizing and BAR aliasing must stay exact.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/nix.c`
- Purpose: CN20K mailbox shim for NIX admin-queue enqueue handling.
- Important symbols: `rvu_mbox_handler_nix_cn20k_aq_enq` simply forwards CN20K request/response structs to generic `rvu_nix_aq_enq_inst` via compatible casts.
- Dependencies/integration/risk: depends on `struct.h` for CN20K-specific AQ struct names and on generic AF NIX logic in `rvu.h`. Study note: this file shows CN20K AQ formats are close enough to reuse the generic implementation directly.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npa.c`
- Purpose: CN20K mailbox shim for NPA admin-queue enqueue handling.
- Important symbols: `rvu_mbox_handler_npa_cn20k_aq_enq` forwards casted CN20K request/response structs to `rvu_npa_aq_enq_inst`; it is also `EXPORT_SYMBOL`ed.
- Dependencies/integration/risk: same pattern as `cn20k/nix.c`, but symbol export suggests external linkage beyond this translation unit. Risk is ABI-assumption-by-cast: structure compatibility with generic NPA AQ handlers is essential and only implicitly enforced here.
