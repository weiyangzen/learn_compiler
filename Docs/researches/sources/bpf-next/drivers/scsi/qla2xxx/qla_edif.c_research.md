# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_edif.c

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_edif.c`
- Purpose: implements EDIF/FC-SP security control flow: application-facing BSG commands, SA database/index management, doorbell/event queues, pending ELS buffering, SA update/delete IOCBs, and EDIF-aware SCSI submission.
- Important symbols:
  - Doorbell/event queue: `struct edb_node`, `qla_edb_*`, `qla_edif_dbell_bsg`, `qla_edif_consume_dbell`, `qla_edif_timer`.
  - Pending ELS queue: `struct enode`, `qla_enode_*`, `qla_pur_get_pending`, `qla24xx_auth_els`.
  - App management entrypoint: `qla_edif_app_mgmt`, dispatching `QL_VND_SC_*` to `qla_edif_app_start/stop/authok/authfail/getfcinfo/getstats/ack`.
  - SA control/indexing: `qla_edif_add_sa_ctl`, `qla_edif_find_sa_ctl_by_index`, `qla24xx_check_sadb_avail_slot`, `qla_edif_sadb_get_sa_index`, `qla_edif_sadb_delete_sa_index`, free-pool helpers.
  - Rekey/delayed RX delete logic: `qla_edif_list_add_sa_update_index`, timer callback `qla2x00_sa_replace_iocb_timeout`, `__chk_edif_rx_sa_delete_pending`, `qla24xx_issue_sa_replace_iocb`.
  - IOCB builders/completions: `qla24xx_sa_update_iocb`, `qla24xx_sa_replace_iocb`, `qla28xx_sa_update_iocb_entry`, `qla28xx_start_scsi_edif`.
- Dependencies/configuration:
  - Depends on many core driver services declared in `qla_gbl.h`: workqueue posting, SRB allocation/start/completion, session deletion, async GFF_ID, AEN posting, PUREX copying, and qpair/buffer/resource management.
  - Uses protocol layouts from `qla_edif.h`, `qla_edif_bsg.h`, and firmware IOCB structures from `qla_fw.h`.
  - Gated at runtime by `hw->flags.edif_enabled`, `DBELL_ACTIVE/INACTIVE`, adapter online state, topology (`N2N_TOPO`), and initiator mode checks.
- Integration role:
  - Acts as the control-plane glue between a userspace authentication app and firmware/hardware state.
  - Maintains two app-visible asynchronous channels: buffered inbound AUTH ELS (`enode`) and doorbell events (`edb_node`).
  - Tracks SA lifecycle in three layers: free bitmaps, per-handle SADB entries, and per-port `edif_sa_ctl` lists; completion paths feed app notifications and teardown.
  - `qla28xx_start_scsi_edif` is the data-plane hook that emits EDIF-enabled Type 6 command IOCBs and updates per-port byte counters.
- Risks:
  - Concurrency is dense: multiple spinlocks (`db_lock`, `pur_lock`, `sadb_lock`, `sadb_fp_lock`, per-port list locks) plus timers and workqueues; ordering mistakes would be hard to diagnose.
  - Some helpers use `list_for_each_entry_safe` without deletion need; safe but noisier than necessary.
  - Delayed RX delete is subtle: it can complete on observed traffic, timer expiry, forced delete, or cleanup paths.
  - BSG reply/error handling is split between synchronous completion and deferred completion; `done`/`bsg_job_done` paths require careful reasoning.
  - `qla28xx_start_scsi_edif` has several early error branches after SG mapping/resource allocation; cleanup is present but should be studied closely in future changes.
- Study notes:
  - Read this file in layers: app/BSG API, event queues, SA bookkeeping, firmware IOCB build/completion, then EDIF SCSI send path.
  - The key state fields are on `fcport->edif`: `*_sa_set`, `*_sa_pending`, `auth_state`, `app_stop`, `app_sess_online`, `rekey_cnt`, and byte counters.
  - RX rekey behavior is the most nuanced part of the implementation.
