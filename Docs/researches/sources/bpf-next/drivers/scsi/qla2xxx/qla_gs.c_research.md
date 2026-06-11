# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_gs.c

Source group: `group-003260-611484c63c30`
Grouped report: `Docs/researches/groups/group-003260-611484c63c30_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_gs.c`
- Purpose: Fibre Channel Generic Services / Name Server / FDMI control path for `qla2xxx`. This file builds CT/SNS requests, submits them through IOCBs or legacy mailbox SNS commands, interprets responses, and drives discovery/registration state for remote fabric ports and the adapter itself.

- Important symbols and flow:
  - IOCB/CT setup: `qla2x00_prep_ms_iocb()`, `qla24xx_prep_ms_iocb()`, `qla2x00_prep_ct_req()`, `qla2x00_chk_ms_status()`. These are the core request builders and completion validators. IOCB fields are little-endian; CT payload fields are big-endian.
  - Legacy fallback for ISP21xx/22xx: `qla2x00_prep_sns_cmd()` plus `qla2x00_sns_*()` variants use the older “Execute SNS Command” mailbox path instead of CT IOCBs.
  - Fabric discovery queries: `qla2x00_ga_nxt()`, `qla2x00_gid_pt()`, `qla2x00_gpn_id()`, `qla2x00_gnn_id()`, `qla2x00_gfpn_id()`, `qla2x00_gff_id()`. These populate `fc_port_t` / `sw_info_t` with port IDs, WWNs, FC-4 types, fabric WWPNs, and feature bits.
  - Async CT passthrough registration: `qla_async_rftid()`, `qla_async_rffid()`, `qla_async_rnnid()`, `qla_async_rsnn_nn()` allocate per-request DMA buffers, submit SRBs, and retry/unmap via `qla2x00_async_sns_sp_done()`.
  - FDMI registration: `qla2x00_fdmi_register()` orchestrates `RHBA`, `RPRT`, `RPA`, and `DHBA` sequences after `qla2x00_mgmt_svr_login()`. Attribute payloads are built by `qla2x00_hba_attributes()` and `qla2x00_port_attributes()`, with FDMI1/FDMI2/SmartSAN variants controlled by `callopt` and `ql2xsmartsan`.
  - Async fabric scan state machine: `qla_fab_async_scan()`, `qla_async_scan_sp_done()`, `qla2x00_find_free_fcp_nvme_slot()`, `qla_fab_scan_finish()`. It issues `GPN_FT`/`GNN_FT` for FCP and optionally NVMe, merges results into `vha->scan.l`, then schedules session create/login/delete work.

- Configuration and capability gates:
  - Hardware-family branches are pervasive: `IS_QLA2100`, `IS_QLA2200`, `IS_FWI2_CAPABLE`, `IS_IIDMA_CAPABLE`, `IS_QLAFX00`, `IS_QLA24XX_TYPE`, `IS_CNA_CAPABLE`, `IS_QLA27XX/28XX`, etc.
  - Discovery/registration behavior also depends on `vha->flags.online`, `vha->flags.nvme_enabled`, NPIV `vp_idx`, SmartSAN global `ql2xsmartsan`, and management-server login state.

- Dependencies and integration role:
  - Depends on driver core types and ops from `qla_def.h` / `qla_target.h`: `scsi_qla_host_t`, `fc_port_t`, `sw_info_t`, `srb_t`, `isp_ops`, work events, DPC flags, session deletion/login helpers.
  - Uses kernel DMA allocation/free, workqueues, `kref`, completion objects, atomic/spinlock synchronization, PCI IDs/VPD, and `utsname()`/host naming for FDMI strings.
  - Integrates directly with firmware transport helpers like `qla2x00_issue_iocb()`, `qla2x00_send_sns()`, `qla2x00_start_sp()`, and downstream session-management paths such as `qla24xx_post_newsess_work()` and `qlt_schedule_sess_for_deletion()`.

- Risks and notable implementation details:
  - Request/response buffers are often shared (`ha->ct_sns_dma`, `fcport->ct_desc.ct_sns`); correctness relies on higher-level serialization and async flag discipline.
  - The async scan pipeline is race-aware but complex: `gen1/gen2`, `scan_flags`, `rscn_gen`, and `chip_reset` are all used to reject stale completions.
  - `qla_fab_scan_finish()` explicitly deduplicates duplicate switch NPORT IDs before reconciling sessions, which suggests real-world switch database inconsistencies are expected.
  - Visible bug risk: in `qla2x00_hba_attributes()`, the FDMI “Firmware version” attribute writes the string via `fw_version_str()` but never resets/sets `alen` before alignment/length calculation, so that attribute length likely reuses the previous block’s size.
  - Several paths treat “already registered” (`CT_EXPL_ALREADY_REGISTERED`) as a recoverable case and retry with delete/re-register or older FDMI versions.

- Study notes:
  - Read this file in three layers: synchronous GS queries, async CT passthrough helpers, then FDMI + full fabric-scan orchestration.
  - Track endian conversions carefully: IOCB structures use `cpu_to_le*`, CT request/response fields use `cpu_to_be*` / `be*_to_cpu`.
  - The most important state outputs are `fcport->d_id`, `port_name`, `node_name`, `fabric_port_name`, `fc4_type`, `fc4_features`, `fp_speed`, plus `vha->scan.l[]` during fabric scan reconciliation.
