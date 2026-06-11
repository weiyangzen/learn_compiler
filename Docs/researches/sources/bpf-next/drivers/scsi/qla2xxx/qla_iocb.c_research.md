# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_iocb.c

Source group: `group-003261-0726445523f4`
Grouped report: `Docs/researches/groups/group-003261-0726445523f4_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_iocb.c`

This file is the main IOCB construction and submission engine for the driver. It maps SCSI/ELS/CT/NVMe/task-management operations into firmware request queue entries, handles SG DMA mapping, continuation IOCBs, T10 DIF/DIX packaging, async control SRBs, and queue ringing across several hardware generations.

- Purpose: translate higher-level driver work items (`srb_t`) into firmware-visible request entries and submit them on the correct request queue, with separate flows for legacy, FWI2/24xx, 82xx, multi-queue, and DIF/DIX-protected commands.
- Important symbols and flows:
  - IOCB sizing/building:
    - `qla2x00_calc_iocbs_32()` and `qla2x00_calc_iocbs_64()` size legacy 32/64-bit command + continuation chains.
    - `qla2x00_build_scsi_iocbs_32()`, `qla2x00_build_scsi_iocbs_64()`, `qla24xx_build_scsi_iocbs()`, `qla24xx_build_scsi_type_6_iocbs()` populate DSDs and continuation IOCBs.
    - `qla2x00_prep_cont_type0_iocb()` / `qla2x00_prep_cont_type1_iocb()` advance the ring and initialize continuation entry types.
  - Queue/handle management:
    - `qla2xxx_get_next_handle()` scans `req->outstanding_cmds` from the current handle and returns the next free slot.
    - `qla2x00_start_iocbs()` writes the producer index with hardware-family-specific register sequences.
    - `__qla2x00_alloc_iocbs()` is the generic control-IOCB allocator for non-SCSI SRBs and also assigns handles when `sp` is present.
  - SCSI submission:
    - `qla2x00_start_scsi()` is the legacy path.
    - `qla24xx_start_scsi()` is the base FWI2/24xx path.
    - `qla2xxx_start_scsi_mq()` is the multi-queue/qpair variant.
    - `qla82xx_start_scsi()` has separate doorbell semantics and switches to type-6 IOCBs when `tot_dsds > ql2xshiftctondsd`.
    - `qla_start_scsi_type6()` handles long CDB / DSD-list style type-6 commands on modern mq paths.
  - DIF/DIX:
    - `qla24xx_configure_prot_mode()` converts SCSI protection mode to firmware protection flags.
    - `qla24xx_build_scsi_crc_2_iocbs()` allocates a CRC context, builds FCP_CMND IU, computes data vs DIF byte counts, and populates bundled or non-bundled DSD chains.
    - `qla24xx_walk_and_build_sglist()`, `..._no_difb()`, `..._prot_sglist()`, and `qla24xx_get_one_block_sg()` are the core SG walkers for data and protection payload construction.
    - `qla24xx_dif_start_scsi()` and `qla2xxx_dif_start_scsi_mq()` are the protected I/O entry points.
  - Markers and control IOCBs:
    - `__qla2x00_marker()`, `qla2x00_marker()`, `qla2x00_issue_marker()` emit synchronization markers.
    - Many builders encode control SRBs: `qla24xx_login_iocb()`, `qla24xx_prli_iocb()`, `qla24xx_logout_iocb()`, `qla24xx_adisc_iocb()`, `qla24xx_tm_iocb()`, `qla24xx_abort_iocb()`, `qla2x00_mb_iocb()`, `qla_nvme_ls()`, `qla25xx_ctrlvp_iocb()`, `qla24xx_prlo_iocb()`, `qla_marker_iocb()`.
    - `qla2x00_start_sp()` is the dispatcher for these non-data/control SRBs and integrates timer setup plus resource acquisition.
  - Async ELS/DCMD lifecycle:
    - `qla24xx_els_dcmd_iocb()` and `qla24xx_els_dcmd2_iocb()` allocate SRBs, DMA payloads, submit ELS commands, and wait or complete asynchronously.
    - `qla2x00_init_async_sp()`, `qla2x00_async_done()`, `qla2x00_sp_release()`, timeout handlers, and per-command free routines manage timer/reference/memory lifetimes.
- Dependencies/configuration:
  - Depends on `qla_def.h`, `qla_target.h`, Linux block/SCSI APIs, SG walking, DMA mapping, timers, completions, and MMIO register helpers.
  - Tied to helper contracts from `qla_inline.h`: `qla24xx_calc_iocbs()`, `host_to_fcp_swap()`, `qla_get_fw_resources()`, `qla_put_fw_resources()`, `qla2x00_reset_active()`, `qla2x00_hba_err_chk_enabled()`.
  - Hardware/runtime branches are extensive: `IS_FWI2_CAPABLE`, `IS_QLAFX00`, `IS_P3P_TYPE`, `IS_QLA83XX`, `IS_QLA27XX`, `IS_QLA28XX`, `IS_SHADOW_REG_CAPABLE`, `DBELL_ACTIVE`.
  - Tunables materially affect behavior: `ql2xshiftctondsd`, `ql2xdbwr`, `ql2xdifbundlinginternalbuffers`, `ql2xenforce_iocb_limit`.
- Integration role:
  - This is the boundary between Linux SCSI/BSG/NVMe-FC control flows and firmware queue ABI.
  - It owns request-ring mutation, `outstanding_cmds[]` registration, DMA map/unmap state flags, and the exact on-wire/on-firmware encoding of IOCB entry layouts.
  - It also couples submission to response-queue servicing by opportunistically calling `qla2x00_process_response_queue()` / `qla24xx_process_response_queue()`.
- Risks:
  - Error paths are intricate: some failures rely on later caller cleanup, others immediately unmap/free; auditing flag ownership such as `SRB_DMA_VALID`, `SRB_CRC_CTX_DMA_VALID`, `SRB_CRC_PROT_DMA_VALID`, `SRB_FCP_CMND_DMA_VALID`, `SRB_DIF_BUNDL_DMA_VALID` is essential.
  - Ring-pointer advancement happens in several helpers and builders; continuation-prep functions mutate `req->ring_index`/`ring_ptr`, so reasoning about queue state requires tracking side effects carefully.
  - DIF bundling allocates extra DMA buffers and DSD lists conditionally; page-boundary checks and `ql2xdifbundlinginternalbuffers` change the memory model significantly.
  - Several paths set `req_cnt = 1` even when total DSDs are larger because extended DSD chains are indirect/type-6 or CRC-context based; this is easy to misread during maintenance.
  - Type-6 and CRC paths enforce CDB length constraints (`>16`, multiple of 4, `QLA_CDB_BUF_SIZE`), creating submission failures for malformed callers.
  - Async ELS handlers may manually clear outstanding handles on abort failure; races around timer expiry, completion, and reference dropping deserve careful review.
- Study notes:
  - Start with `qla2x00_start_scsi()`, `qla24xx_start_scsi()`, `qla2xxx_start_scsi_mq()`, and `qla2x00_start_sp()`; these are the top-level submission funnels.
  - Then map each data path to its DSD builder: legacy 32/64-bit, type-7, type-6, and CRC-2.
  - The most ABI-sensitive structures are the IOCB layouts written directly into request rings and the FCP_CMND / CRC context DMA payloads; endian conversion and field ordering are critical.
  - Resource limiting is not local policy; this file depends on the quota/accounting rules defined in `qla_inline.h`.
