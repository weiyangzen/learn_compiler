## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mng_tlv.c`
- Purpose: decodes MFW TLV requests from shared memory, classifies them by protocol group, fills requested values from driver-maintained telemetry/state, and writes the updated TLV buffer back before sending `DRV_MSG_CODE_GET_TLV_DONE`.
- Important symbols: `TLV_TYPE/LENGTH/FLAGS` byte macros; `struct qed_tlv_parsed_buf` scratch/value carrier; group classifier `qed_mfw_get_tlv_group()`; per-group extractors `qed_mfw_get_gen_tlv_value()`, `_eth_`, `_fcoe_`, `_iscsi_`; formatter `qed_mfw_get_tlv_time_value()`; orchestration in `qed_mfw_update_tlvs()` and `qed_mfw_process_tlv_req()`.
- Dependencies: relies on `qed_mfw_fill_tlv_data()` to populate a `union qed_mfw_tlv_data`, MCP shared-memory layout (`public_global`, `SECTION_*` macros), endian helpers, `qed_rd/qed_wr`, and MCP command transport.
- Integration role: this is the driver side of a firmware-management telemetry ABI. It bridges firmware TLV requests to personality-specific driver stats and status, with explicit filtering for ETH/FCoE/iSCSI personalities before updating the shared buffer.
- Risks: `qed_mfw_get_tlv_group()` uses `*tlv_group = QED_MFW_TLV_FCOE` for FCoE while other cases use `|=`, so a mixed TLV request can lose previously discovered groups if an FCoE TLV is encountered later. TLV walking trusts `tlv_length` from the shared buffer and does not visibly validate malformed lengths against `size`. `qed_mfw_get_tlv_time_value()` mutates the source time fields while “sanitizing” them and encodes variable-width decimal fields into a fixed 14-byte string, which is compact but ambiguous.
- Study notes: the code distinguishes wire/storage endianness carefully: it reads 32-bit words from MCP, converts big-endian to CPU, edits in little-endian TLV layout, then converts back on write. Many TLVs are presence-gated by `*_set` flags, so “not available” is represented by leaving the TLV unchanged.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.c`
- Purpose: implements the QED NVMe/TCP offload control plane: PF start/stop, connection allocation/release, connection ramrods, async event dispatch, and export of the `qed_nvmetcp_ops` table.
- Important symbols: async callback bridge `qed_nvmetcp_async_event()`, function ramrods `qed_sp_nvmetcp_func_start()/stop()`, per-connection ramrods `qed_sp_nvmetcp_conn_offload()/update()/terminate()/clear_sq()`, pool management `qed_nvmetcp_allocate_connection()/acquire_connection()/release_connection()`, and public ops table `qed_nvmetcp_ops_pass`.
- Dependencies: uses SPQ/ramrod infrastructure, context manager CID allocation, `qed_chain` PBL-backed queues (`r2tq`, `xhq`, `uhq`), LL2 queue resources, IGU SB lookup, firmware HSI structs, and device-wide `cdev->connections` hash.
- Integration role: this is the protocol-specific backend behind `linux/qed/qed_nvmetcp_if.h`. Upper layers get opaque handles, FW CIDs, doorbell addresses, task memory metadata, and helper initializers for NVMe/TCP task contexts.
- Risks: hashed connection lookup/manipulation is not visibly synchronized here, so correctness depends on external serialization. `qed_nvmetcp_stop()` refuses to stop if `cdev->connections` is non-empty, making leaked handles a hard shutdown blocker. Resource cleanup is asymmetric by design: acquired connections are recycled on a free list, while dynamically allocated queue chains are only fully freed from the free list during module teardown.
- Study notes: offload setup programs both TCP and NVMe/TCP-specific fields, including queue PBLs, MAC/IP addressing, keepalive, CQ routing, and `cccid/itid` table metadata. Personality gating happens at a higher layer; this file assumes NVMe/TCP is already selected and enabled.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.h`
- Purpose: declares NVMe/TCP driver-private state, per-connection state, protocol constants, and compile-time stubs when `CONFIG_QED_NVMETCP` is disabled.
- Important symbols: `QED_NVMETCP_FW_CQ_SIZE`, TCP timer defaults, `struct qed_nvmetcp_info` for pool/event state, `struct qed_hash_nvmetcp_con` for `cdev->connections`, and `struct qed_nvmetcp_conn` carrying queue, TCP, and NVMe/TCP offload fields.
- Dependencies: pulls in QED core, HSI, MCP/SPQ headers, chain support, and the public NVMe/TCP interface header.
- Integration role: shared contract between `qed_nvmetcp.c` and other driver components; its struct layout is the in-memory source used to populate firmware ramrods.
- Risks: `free_on_delete` is present but not exercised in the visible implementation, so ownership conventions must be learned from adjacent code. `abortive_dsconnect` appears misspelled and propagates into implementation, which is harmless internally but easy to misread.
- Study notes: the disabled-config inline stubs return `-EINVAL` for allocation and no-op for setup/free, so callers must handle “feature compiled out” cleanly.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.c`
- Purpose: builds firmware task contexts and SQEs for NVMe/TCP host read/write, init-connection-request, and cleanup tasks.
- Important symbols: `nvmetcp_is_slow_sgl()`, `init_scsi_sgl_context()`, `init_sqe()`, `init_default_nvmetcp_task()`, `init_ustorm_task_contexts()`, `init_rw_nvmetcp_task()`, and exported initializers `init_nvmetcp_host_read_task()`, `init_nvmetcp_host_write_task()`, `init_nvmetcp_init_conn_req_task()`, `init_cleanup_task_nvmetcp()`.
- Dependencies: firmware/common HSI headers for task-context layout, NVMe/TCP PDU and command structs, endian helpers, and storage SGL descriptors.
- Integration role: this is ABI-sensitive packing code. It translates OS-side task descriptions into the exact multi-storm context images and WQE metadata expected by firmware.
- Risks: several behaviors are tightly coupled to firmware quirks, especially the explicit `__swab32()` header copying called out as temporary. `init_cleanup_task_nvmetcp()` only emits an SQE and does not initialize the full task context, so callers must not expect a complete context image from it.
- Study notes: read/write tasks split SGL ownership between Ystorm transmit-side state and Mstorm receive-side state. “Slow I/O” is a specific firmware mode triggered by SGL shape, not just SGE count. `exp_data_acked` handling differs between host write and host read, which matters for transport progress accounting.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.h`
- Purpose: exposes NVMe/TCP task-initialization entry points behind `CONFIG_QED_NVMETCP`.
- Important symbols: prototypes for `init_nvmetcp_host_read_task()`, `init_nvmetcp_host_write_task()`, `init_nvmetcp_init_conn_req_task()`, and `init_cleanup_task_nvmetcp()`.
- Dependencies: includes the public/common NVMe/TCP and storage HSI headers needed by callers to supply the right task/PDU structures.
- Integration role: narrow ABI between the control-plane driver (`qed_nvmetcp.c`) and any caller that needs to prepare per-task context images.
- Risks: the `#else` branch intentionally declares nothing, so unconditional callers must already be shielded by config checks.
- Study notes: this header is thin by design; the behavior lives entirely in the `.c` implementation and is firmware-layout-sensitive.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.c`
- Purpose: manages out-of-order receive buffering as “archipelagos” of per-connection “isles”, plus global free/ready buffer lists and a circular CQE history.
- Important symbols: lookup helpers `qed_ooo_seek_archipelago()` / `qed_ooo_seek_isle()`, lifecycle `qed_ooo_alloc()/setup()/free()`, release helpers for one/all connections, free/ready buffer queue helpers, and mutation helpers `qed_ooo_delete_isles()`, `qed_ooo_add_new_isle()`, `qed_ooo_add_new_buffer()`, `qed_ooo_join_isles()`.
- Dependencies: uses QED context APIs to size per-protocol connection ranges, Linux list primitives, DMA-coherent buffer ownership, and personalities `QED_PCI_ISCSI`, `QED_PCI_NVMETCP`, `QED_PCI_ETH_RDMA`, `QED_PCI_ETH_IWARP`.
- Integration role: protocol-neutral OOO bookkeeping shared by TCP ULPs and iWARP. It tracks reassembly fragments and promotes complete data to a ready queue for later consumption.
- Risks: no locking is visible, so callers must serialize access. `qed_ooo_join_isles()` removes the right isle from the archipelago before validating the left isle; if left-isle lookup somehow fails, topology is already modified. Indexing is derived from low 16 bits of `cid`, so incorrect `cid_base`/protocol selection would misaddress the archipelago array.
- Study notes: “archipelago/isle” is purely a list-modeling convention: one archipelago per connection, ordered isles within it, ordered buffers within each isle. Statistics `cur_isles_number`, `max_isles_number`, and `gen_isles_number` provide lightweight observability.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.h`
- Purpose: defines the OOO buffer/isle/archipelago/history data structures and the exported helper API, with config-disabled stubs.
- Important symbols: capacity constants `QED_MAX_NUM_ISLES` and `QED_MAX_NUM_OOO_HISTORY_ENTRIES`; `struct qed_ooo_buffer`, `struct qed_ooo_isle`, `struct qed_ooo_archipelago`, `struct qed_ooo_history`, `struct qed_ooo_info`; left/right insertion selectors `QED_OOO_LEFT_BUF` / `QED_OOO_RIGHT_BUF`.
- Dependencies: basic Linux types/list support plus `qed.h` for shared types like `struct ooo_opaque`.
- Integration role: shared private header for OOO-enabled personalities. Callers use it to manage DMA-backed RX fragments and connection-local reordering state.
- Risks: disabled-config comments say `CONFIG_QED_ISCSI` even though the guard is `CONFIG_QED_OOO`, which is minor but confusing. The API is pointer-heavy and exposes internal lists directly, so misuse can easily corrupt list topology.
- Study notes: the stubs are complete no-ops or `NULL`/`-EINVAL`, making OOO support easy to compile out without changing call sites.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.c`
- Purpose: implements hardware PTP control for QED Ethernet: resource locking, RX/TX timestamp reads, PHC reads, packet filter programming, frequency adjustment, and global enable/disable.
- Important symbols: port-to-lock mapper `qed_ptcdev_to_resc()`, lock helpers `qed_ptp_res_lock()/unlock()`, timestamp readers `qed_ptp_hw_read_rx_ts()/read_tx_ts()/read_cc()`, filter configurator `qed_ptp_hw_cfg_filters()`, frequency adjustment `qed_ptp_hw_adjfreq()`, and exported ops table `qed_ptp_ops_pass`.
- Dependencies: MCP resource lock API, PTT register access, hardware revision checks (`QED_IS_BB_B0`, `QED_IS_AH`), and a dense set of PTP-related register macros from `qed_reg_addr.h`.
- Integration role: this is the hardware-facing backend for `qed_eth_ptp_ops`, translating user/PTP stack requests into NIG/TSGEN programming.
- Risks: only one PF per port may own the PTP block; fallback ownership rules for older MFW are encoded here and can return `-EBUSY`. `qed_ptp_hw_adjfreq()` performs approximation math with several rounding heuristics; behavior is deliberate but nontrivial to audit. The enable path stores a long-lived `p_ptp_ptt`, so disable/cleanup ordering matters.
- Study notes: timestamp validity is driven by a bit in `*_BUF_SEQID`; successful reads explicitly reset that register to arm the next sample. Filter programming reuses one `enable_cfg`/`rule_mask` scheme for both RX and TX, with TX optionally disabled independently.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.h`
- Purpose: publishes the PTP ops table symbol.
- Important symbols: `extern const struct qed_eth_ptp_ops qed_ptp_ops_pass;`
- Dependencies: depends on `struct qed_eth_ptp_ops` being visible through other included headers at call sites.
- Integration role: tiny declaration header used by the Ethernet/PTP integration path.
- Risks: none in the visible file beyond its reliance on external type declarations.
- Study notes: this header exists mainly to avoid exposing the larger implementation file to unrelated code.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.c`
- Purpose: provides the main RDMA control plane for both RoCE and iWARP personalities: resource bitmap management, device/port capability setup, FW start/stop, CQ/QP/SRQ/TID APIs, interrupt plumbing, DPM toggling, and exported `qed_rdma_ops`.
- Important symbols: generic bitmap helpers `qed_rdma_bmap_alloc*()` / `qed_bmap_release_id()` / `qed_rdma_bmap_free()`, lifecycle `qed_rdma_info_alloc()/free()`, core allocation/setup/start/stop path `qed_rdma_alloc()/setup()/start_fw()/stop()`, query helpers, CQ/QP/SRQ/TID operations, and `qed_rdma_ops_pass`.
- Dependencies: broad integration with context/ILT management, SPQ ramrods, LL2, MCP drain, RoCE/iWARP submodules, PCI config capability reads, interrupt tables, and many resource macros (`RESC_*`, `FEAT_NUM`, `QED_ELEM_*`).
- Integration role: central personality-agnostic RDMA façade. It owns shared RDMA resources and dispatches protocol-specific behavior to `qed_roce.*` or `qed_iwarp.*`.
- Risks: many operations rely on strict lock discipline around shared bitmaps; violations elsewhere would be hard to debug. Error handling is generally careful, but some flows allocate bitmap IDs before later ILT/SPQ steps and require multi-stage unwind. `qed_rdma_stop()` always calls `qed_rdma_free()` after ramrod submission, so callers must treat stop as terminal for all cached resource pointers.
- Study notes: the file distinguishes “CID map” allocation from “real CID map” liveness, allowing asynchronous protocol submodules to free paired responder/requester contexts later. Device capabilities are partly static constants and partly derived from firmware/resource sizing, config knobs, and PCI features.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.h`
- Purpose: defines RDMA-wide constants, bitmap structures, runtime RDMA state, QP state, and helper prototypes/stubs.
- Important symbols: limits such as `QED_RDMA_MAX_WQE`, `QED_RDMA_MAX_MR_SIZE`, `QED_RDMA_MAX_CQE_*`; `struct qed_bmap`; `struct qed_rdma_info`; `struct qed_rdma_qp`; helper `qed_rdma_is_xrc_qp()`.
- Dependencies: includes public QED/RDMA interfaces plus private iWARP/RoCE headers.
- Integration role: shared private header for `qed_rdma.c` and protocol-specific submodules; it is the common in-memory schema for QPs, resource maps, and device state.
- Risks: `struct qed_rdma_info` contains several bitmap members (`qp_map`, `tcp_cid_map`) that are not populated in the visible implementation, so understanding “unused vs. used elsewhere” requires adjacent files. Bitfield-style `u8 active:1` is compact but easy to miss in debugging.
- Study notes: compile-time stubs only cover the top-level alloc/free and DPM helpers; the rest of the prototypes are always present because they are used within the RDMA-enabled build.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_reg_addr.h`
- Purpose: central register-address and bitfield definition header for QED hardware blocks.
- Important symbols/configuration: thousands of `#define`s for block base addresses, debug windows, PTP registers, parser/search registers, doorbell/DORQ controls, DMAE, IGU, QM, PRS, NIG, memory maps, and bitfield masks/shifts.
- Dependencies: consumed throughout the driver by low-level register read/write paths; no logic here, but the numeric constants are part of the hardware ABI.
- Integration role: foundational hardware binding layer. Files in this group visibly depend on its PTP, parser, DORQ, shared-memory, and CNQ-related register definitions.
- Risks: this header is ABI-critical and mostly untyped macros, so wrong macro selection or chip-family mismatch would silently program the wrong register. Duplicate-looking names for similar blocks/revisions are intentional but easy to misuse.
- Study notes: for this subset, the most relevant clusters are PTP (`NIG_REG_*PTP*`, `NIG_REG_TSGEN_*`), RDMA/parser (`PRS_REG_SEARCH_ROCE`, `PRS_REG_LIGHT_L2_ETHERTYPE_EN`, `DORQ_REG_PF_DPM_ENABLE`), and MCP/shared-memory support.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.c`
- Purpose: implements RoCE-specific QP lifecycle, async event handling, GID/MAC packing, protocol-specific hardware setup, DPM/DCBX interaction, and destroy/query/modify flows used by the generic RDMA layer.
- Important symbols: async dispatcher `qed_roce_async_event()`, CID allocation `qed_roce_alloc_cid()`, real-CID tracking helpers, requester/responder ramrod builders `qed_roce_sp_create_*()`, modifiers `qed_roce_sp_modify_*()`, destroy/query flows, and setup/init helpers `qed_roce_setup()` / `qed_roce_init_hw()`.
- Dependencies: depends on `qed_rdma_info`, SPQ ramrods, DMA-coherent ORQ/IRQ allocation, DCBX priority-to-TC mapping, LL2/parser registers, and firmware event formats.
- Integration role: RoCE protocol backend for `qed_rdma.c`. It owns paired responder/requester offload semantics and the asynchronous CID-release model.
- Risks: CID allocation assumes adjacent responder/requester IDs; failure to preserve adjacency is treated as fatal. Destroy is split across sync and async phases, so resource lifetime extends past some API returns. The stop path waits for `real_cid_map` to drain with a timeout, which can leave a warning and forced cleanup if firmware events do not arrive.
- Study notes: QPs are modeled as paired contexts: even ICID responder, odd ICID requester. `qed_rdma_copy_gids()` special-cases RoCEv2/IPv4 by placing IPv4 in the highest dword and zeroing the rest, matching firmware layout expectations.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.h`
- Purpose: declares the RoCE backend API and provides a config-guarded DPM/DCBX stub.
- Important symbols: prototypes for `qed_roce_setup()`, `qed_roce_stop()`, `qed_roce_init_hw()`, `qed_roce_alloc_cid()`, `qed_roce_destroy_qp()`, `qed_roce_query_qp()`, `qed_roce_modify_qp()`, plus `qed_roce_dpm_dcbx()`.
- Dependencies: relies on RDMA/QP types from surrounding headers.
- Integration role: interface layer between generic RDMA code and the RoCE-specific implementation.
- Risks: only `qed_roce_dpm_dcbx()` is config-guarded here; the rest assume RDMA build context.
- Study notes: small header; the behavioral complexity is entirely in `qed_roce.c`.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.c`
- Purpose: implements driver self-tests for memory, interrupt, register, clock, and NVRAM integrity.
- Important symbols: `qed_selftest_memory()`, `qed_selftest_interrupt()`, `qed_selftest_register()`, `qed_selftest_clock()`, `qed_selftest_nvram()`.
- Dependencies: uses SP heartbeat ramrods, PTT acquisition, MCP BIST commands, MCP NVM image enumeration/attribute queries, raw NVM reads, and Linux `crc32`.
- Integration role: maintenance/diagnostic entry points for upper management tooling or ethtool-like self-test hooks.
- Risks: the memory and interrupt self-tests are both implemented as heartbeat ramrods in the visible code, so they verify responsiveness more than deep functional coverage. NVRAM CRC validation skips `NVM_TYPE_MDUMP` explicitly because crash-dump collection invalidates its CRC; any consumer expecting uniform CRC coverage should know that exception.
- Study notes: NVRAM validation converts the image body to big-endian word order before CRCing, matching firmware image format rather than host memory order. Buffer lifetime in the loop is carefully reset to avoid double-free on later failures.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.h`
- Purpose: declares the public self-test API and documents each entry point briefly.
- Important symbols: prototypes for the five self-test functions.
- Dependencies: only basic types plus external `struct qed_dev` declaration from included users.
- Integration role: interface header for whichever layer exposes or invokes self-tests.
- Risks: comments describe generic “Perform X test” behavior without the implementation nuance visible in `.c`, especially for heartbeat-backed tests.
- Study notes: this header is conventional and thin; the key value is the stable API surface rather than extra configuration.
