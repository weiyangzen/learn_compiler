## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt.h`
- Purpose: master private header for the `bnxt_en` driver. It defines hardware descriptor/completion layouts, ring/doorbell math, per-ring and per-device state, firmware/resource capability flags, health state, filter/VNIC/link bookkeeping, and the driver-wide function prototypes used across the BNXT implementation.
- Important symbols/configuration: packed HW-facing structs (`tx_bd`, `tx_bd_ext`, `rx_bd`, `tx_cmp`, `rx_cmp`, TPA variants, `nqe_cn`) plus many bitfield macros; ring sizing/page selection (`BNXT_PAGE_SHIFT`, `RX_DESC_CNT`, `BNXT_MAX_*_DESC_CNT`); opaque/completion index helpers (`SET_TX_OPAQUE`, `TX_CMP_SQ_CONS_IDX`, `RING_*`, `NEXT_*`); doorbell formats (`DB_*`, `DBR_*`) and write helpers (`bnxt_writeq*`, `bnxt_db_write*`); central runtime structs (`bnxt`, `bnxt_napi`, `bnxt_{rx,tx,cp}_ring_info`, `bnxt_vnic_info`, `bnxt_link_info`, `bnxt_fw_health`, `bnxt_ctx_mem_type`).
- Dependencies: heavily tied to Linux net/core APIs (`net_device`, NAPI, XDP, page_pool, ethtool, devlink, DIM, rhashtable) and BNXT firmware/HWRM ABI constants from Broadcom headers. Many macros assume little-endian wire layout and chip-generation-specific behavior (`P3/P4/P5/P7`, PF vs VF, SR-IOV, TEE, DCB, FLOWER, DEBUG_FS).
- Integration role: every BNXT source file depends on this for shared ABI definitions and for navigating the object graph: `bnxt` owns NAPI objects, which own completion rings and point to RX/TX rings; VNIC/filter/devlink/DCB/coredump code all hang off fields declared here.
- Risks: easy to break HW ABI via wrong packing/bit masks; ring wrap logic depends on producer/consumer masks and toggle bits; ordering-sensitive MMIO paths differ on 32-bit vs 64-bit and P5+ vs older chips; many feature gates are compile-time and firmware-capability dependent, so state combinations are complex.
- Study notes: start with `struct bnxt`, then `bnxt_napi` and ring structs, then descriptor/completion formats, then capability/state flags. The inline helpers at the end show the key invariants for TX availability, ext-BD setup, doorbells, SR-IOV checks, and RSS hash interpretation.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.c`
- Purpose: implements firmware/driver coredump retrieval, crashdump copying, and packaging of dump metadata into BNXT-specific segment and trailer records.
- Important symbols/configuration: `bnxt_bstore_to_seg_id[]` maps backing-store context types to coredump segment IDs; `bnxt_hwrm_dbg_dma_data()` is the generic multi-segment HWRM DMA fetch loop; `bnxt_hwrm_dbg_coredump_{list,initiate,retrieve}()` wrap firmware dump commands; `bnxt_fill_coredump_seg_hdr()`, `bnxt_fill_coredump_record()`, and `bnxt_fill_drv_seg_record()` build the on-buffer metadata; `__bnxt_get_coredump()` assembles live/driver dumps, while `bnxt_copy_crash_dump()` serves pre-captured crash data from host DDR.
- Dependencies: depends on HWRM request helpers from `bnxt_hwrm.h`, dump record layouts/macros from `bnxt_coredump.h`, backing-store helpers from `bnxt.h` (`bnxt_copy_ctx_mem`, `bnxt_bs_trace_avail`, `bnxt_bstore_to_trace`, `bp->ctx`, `bp->fw_crash_mem`), and optional TEE firmware support for SoC DDR crashdump copies.
- Integration role: provides the binary dump payloads later exposed through ethtool/devlink health dump paths. It is also the bridge between firmware-reported coredump segments and locally stored driver context/backing-store segments.
- Risks: buffer accounting is delicate. `BNXT_COREDUMP_BUF_LEN()` reserves trailer space, and the code mixes “predicted” firmware length with actual retrieved length; partial segment retrievals, `-ENOBUFS`, or unexpected zero-segment lists can truncate output. Command-line capture reads user memory and falls back to `current->comm`.
- Study notes: trace the control flow from `bnxt_get_coredump_length()` to `bnxt_hwrm_get_dump_len()` and then `bnxt_get_coredump()`. The most reusable pattern is the sequence-numbered HWRM DMA loop in `bnxt_hwrm_dbg_dma_data()`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.h`
- Purpose: shared coredump ABI header for BNXT-specific dump headers, trailer records, DMA helper metadata, and public coredump APIs.
- Important symbols/configuration: on-dump record formats `bnxt_coredump_segment_hdr`, `bnxt_coredump_record`, `bnxt_driver_segment_record`; segment ID namespace (`BNXT_CTX_MEM_SEG_*`, `BNXT_VER_GET_COMP_ID`, `BNXT_DRV_COMP_ID`); fixed buffer sizes (`BNXT_CRASH_DUMP_LEN`, `COREDUMP_LIST_BUF_LEN`, `COREDUMP_RETRIEVE_BUF_LEN`); DMA aggregation helper `bnxt_hwrm_dbg_dma_info`; `BNXT_COREDUMP_BUF_LEN(len)` reserves the final `bnxt_coredump_record`.
- Dependencies: includes time/utsname/rtc kernel headers and uses `BNXT_CTX_*` values from `bnxt.h`; also relies on HWRM debug constants from Broadcom HSI headers for request flags.
- Integration role: consumed by coredump collection code and by higher-level callers that need lengths or binary dump generation.
- Risks: these structs are effectively a binary format contract; field size/order changes would break consumers. The segment ID definitions mix generated offsets (`0x200 + ctx type`) with fixed small IDs for trace/log segments, so readers must not assume one contiguous range.
- Study notes: treat this as the dump file format reference. `BNXT_COREDUMP_BUF_LEN()` explains why the `.c` code leaves space at the end for the final summary record.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.c`
- Purpose: implements DCB/IEEE 802.1Qaz integration for BNXT: ETS, PFC, application priority, DSCP-to-priority mapping, DCBX mode handling, and driver-side caching of queried settings.
- Important symbols/configuration: queue/TC mapping helpers (`bnxt_queue_to_tc`, `bnxt_queue_remap`); HWRM config/query wrappers for priority-to-CoS, CoS-to-bandwidth, PFC, DCBX structured app data, and DSCP capabilities; validation path `bnxt_ets_validate()`; dcbnl ops entry points (`bnxt_dcbnl_ieee_*`, `bnxt_dcbnl_{get,set}dcbx`); top-level lifecycle `bnxt_dcb_init()` / `bnxt_dcb_free()`.
- Dependencies: only active under `CONFIG_BNXT_DCB`; integrates with Linux `dcbnl` APIs, RDMA constants (`ETH_P_IBOE`, `ROCE_V2_UDP_DPORT`), and BNXT HWRM commands. It relies on fields in `struct bnxt` such as `max_tc`, `max_lltc`, `q_info[]`, `tc_to_qidx[]`, `ieee_{ets,pfc}`, `fw_cap`, and `phy_flags`.
- Integration role: translates OS DCB configuration into firmware queue scheduling and pause behavior. It also forces queue-profile-aware remapping so PFC-enabled traffic classes land on lossless queues before pushing PFC config.
- Risks: runtime reconfiguration can close/reopen the NIC (`bnxt_queue_remap()`), so failures mid-sequence may leave partially updated policy. Firmware-version gates silently disable features (`hwrm_spec_code` checks). ETS validation avoids over-100% bandwidth and starvation but assumes visible `max_tc`/queue topology are accurate.
- Study notes: the key design is “cache if queried from firmware, push if host-managed.” Follow `bnxt_dcb_init()` to see how host-managed vs LLD-managed DCBX is decided, then `bnxt_dcbnl_ieee_setets()` / `setpfc()` for the main mutation flows.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.h`
- Purpose: small companion header for DCB support types, queue-profile helpers, and exported init/free entry points.
- Important symbols/configuration: `struct bnxt_dcb` caches `max_tc`, `ieee_pfc`, `ieee_ets`, `dcbx_cap`, `default_pri`; `struct bnxt_cos2bw_cfg` mirrors firmware queue bandwidth config layout; `struct bnxt_dscp2pri_entry` is the one-entry DMA payload for DSCP mapping; helpers `BNXT_LLQ()` and `BNXT_CNPQ()` classify queue service profiles; `HWRM_STRUCT_DATA_SUBTYPE_HOST_OPERATIONAL` names the structured-data subtype.
- Dependencies: depends on `net/dcbnl.h` plus Broadcom HSI queue profile constants.
- Integration role: keeps the firmware payload layouts and queue-profile predicates shared between `bnxt_dcb.c` and the rest of the driver.
- Risks: `struct bnxt_cos2bw_cfg` is layout-sensitive because it is copied directly into HWRM request fields; wrong packing or field interpretation would corrupt queue bandwidth programming.
- Study notes: this file is mostly an ABI shim; the only nontrivial semantics are the queue-profile macros used during PFC-driven remapping.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.c`
- Purpose: exposes a minimal debugfs view of DIM state per RX completion ring.
- Important symbols/configuration: global mount `bnxt_debug_mnt`; `debugfs_dim_read()` renders current `struct dim` fields into text; `debugfs_dim_ring_init()` creates one file per ring under `dim/`; `bnxt_debug_dev_init()` creates a PCI-device directory and populates RX-ring entries; `bnxt_debug_{init,exit}` manage the top-level `bnxt_en` debugfs directory.
- Dependencies: `CONFIG_DEBUG_FS`, debugfs APIs, PCI naming, and the `struct dim` embedded in `bnxt_cp_ring_info`.
- Integration role: read-only observability for adaptive interrupt moderation decisions. It walks `bp->bnapi[]` and only exports rings that actually have RX rings.
- Risks: `debugfs_dim_ring_init()` uses a `static char qname[12]`; debugfs likely copies the name, but the static scratch buffer makes the code non-reentrant-looking. Output is best-effort and can race with DIM state changes because there is no locking around field reads.
- Study notes: useful for understanding how DIM is wired into BNXT: the debugfs code confirms the interesting state lives in `bnxt_cp_ring_info.dim`, not in TX/RX ring structs directly.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.h`
- Purpose: optional debugfs interface declaration header with no-op stubs when debugfs is disabled.
- Important symbols/configuration: prototypes for `bnxt_debug_init`, `bnxt_debug_exit`, `bnxt_debug_dev_init`, `bnxt_debug_dev_exit`; `#ifdef CONFIG_DEBUG_FS` fallback inline empties.
- Dependencies: includes `bnxt.h` and Broadcom HSI, though the functions only need `struct bnxt *`.
- Integration role: lets the rest of the driver call debugfs hooks unconditionally without scattering `#ifdef CONFIG_DEBUG_FS`.
- Risks: none beyond normal config skew; the no-op stubs mean callers must not rely on side effects when debugfs is compiled out.
- Study notes: standard kernel optional-feature header pattern.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.c`
- Purpose: implements BNXT devlink support: flash update, reload/reinit, firmware activation, firmware health reporters, dump/export, selftests, devlink info/version reporting, NVM-backed devlink params, and optional remote-reset control.
- Important symbols/configuration: firmware health path (`__bnxt_fw_recover`, `bnxt_fw_diagnose`, `bnxt_fw_dump`, `bnxt_fw_recover`, reporter create/destroy/status helpers); reload path (`bnxt_dl_reload_down/up`) covering `DRIVER_REINIT` and `FW_ACTIVATE`; livepatch handling (`bnxt_dl_livepatch_activate`, `bnxt_dl_livepatch_info_put`); NVM param plumbing (`nvm_params[]`, `bnxt_hwrm_nvm_req`, param get/set/validate); info reporting (`bnxt_dl_info_get`, `bnxt_hwrm_get_nvm_cfg_ver`); registration (`bnxt_dl_register`, `bnxt_dl_unregister`).
- Dependencies: deep integration with devlink core, netdevice locking, BNXT HWRM helpers, NVM helpers, coredump routines, PTP/VF-representor helpers, and firmware capability bits from `struct bnxt`. Behavior is heavily gated by PF/VF role, HWRM spec version, chip generation, and `fw_cap` flags.
- Integration role: this is the management/control-plane face of the driver. It exposes firmware state and persistent configuration to userspace, ties devlink health to internal `bnxt_fw_health`, and coordinates destructive operations like reset/reload with NIC open/close and SR-IOV state.
- Risks: locking/state sequencing is complex. Reload paths mix `rtnl_lock`, `netdev_lock`, NIC close/open, VF rep teardown, ULP stop/start, and asynchronous FW activation wait loops. Misordered state-bit handling could wedge recovery. NVM parameter access depends on exact bit-width/dimensions and special inversions like `GRE_VER_CHECK`.
- Study notes: three high-value traces are `bnxt_dl_register()` for object model, `bnxt_dl_reload_down/up()` for lifecycle control, and `bnxt_fw_diagnose()` for how firmware health status is converted into devlink-visible severity/remedy.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.h`
- Purpose: shared devlink helper header for BNXT-specific devlink private data, NVM parameter metadata, and exported health/register APIs.
- Important symbols/configuration: `struct bnxt_dl` stores backpointer plus `remote_reset`; inline helpers `bnxt_get_bp_from_dl`, `bnxt_dl_remote_reload`, `bnxt_dl_get_remote_reset`, `bnxt_dl_set_remote_reset`; NVM offsets and bounds (`NVM_OFF_*`, `BNXT_MSIX_VEC_*`, cfg version sizes); enums for NVM directory types and version reporting types; `struct bnxt_dl_nvm_param`.
- Dependencies: expects devlink types/macros and `struct bnxt`; offset constants match firmware NVM variable layout.
- Integration role: centralizes the metadata needed by `bnxt_devlink.c` to expose persistent devlink params and remote reload bookkeeping.
- Risks: the hard-coded NVM offsets/bit widths are firmware ABI knowledge; mismatches would read or write the wrong persistent fields.
- Study notes: use this as the map for devlink parameter IDs to NVM storage locations before reading the get/set helpers in `bnxt_devlink.c`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dim.c`
- Purpose: DIM workqueue callback that applies adaptive RX interrupt moderation to a completion ring.
- Important symbols/configuration: `bnxt_dim_work()` locates `struct dim`, parent `bnxt_cp_ring_info`, and owning `bnxt_napi`; obtains `net_dim_get_rx_moderation(dim->mode, dim->profile_ix)`; writes `usec`/`pkts` into `cpr->rx_ring_coal`; pushes settings via `bnxt_hwrm_set_ring_coal()`; resets DIM state to `DIM_START_MEASURE`.
- Dependencies: Linux DIM library and the BNXT completion-ring/NAPI embedding layout declared in `bnxt.h`.
- Integration role: this is the active bridge from DIM’s generic tuning engine to BNXT firmware ring-coalescing configuration.
- Risks: no explicit error handling from `bnxt_hwrm_set_ring_coal()`, so failed HWRM updates leave DIM state advanced anyway. The container-of chain assumes `dim` is always the `cp_ring.dim` member.
- Study notes: together with `bnxt_debugfs.c`, this file shows the full DIM loop: observe state in debugfs, and apply new moderation here.
