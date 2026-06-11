# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_hbadisc.c

Source group: `group-003224-45afc0701fbc`
Grouped report: `Docs/researches/groups/group-003224-45afc0701fbc_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_hbadisc.c`

- **Purpose:** Core discovery / link-management logic for the `lpfc` Fibre Channel HBA driver. This file owns worker-thread event dispatch, link up/down transitions, remote-node (`lpfc_nodelist`) lifecycle, rport registration/unregistration, discovery timeout handling, mailbox completion handlers, and SLI4 FCoE/FCF selection and failover.

- **Important symbols and state machines:**  
  `lpfc_do_work()`, `lpfc_work_done()`, and `lpfc_work_list_done()` are the central deferred-execution path for interrupt/timer/mailbox work.  
  `lpfc_nlp_set_state()`, `lpfc_nlp_reg_node()`, `lpfc_nlp_unreg_node()`, `lpfc_drop_node()`, `lpfc_nlp_get()/put()` manage remote-node state, backend registration, and refcounted lifetime.  
  `lpfc_disc_start()`, `lpfc_disc_timeout_handler()`, `lpfc_set_disctmo()`, `lpfc_can_disctmo()` drive discovery progress and recovery.  
  `lpfc_linkdown()`, `lpfc_linkup()`, `lpfc_linkdown_port()`, `lpfc_port_link_failure()` coordinate port-wide teardown/restart.  
  Large families of mailbox completions (`lpfc_mbx_cmpl_*`) advance discovery, VPI/VFI/FCFI registration, topology reads, and FCF scanning.

- **Configuration / flags visible here:** Behavior branches heavily on `phba->sli_rev` (SLI3 vs SLI4), `HBA_FCOE_MODE`, `HBA_FIP_SUPPORT`, `LPFC_SLI3_NPIV_ENABLED`, `cfg_enable_fc4_type`, `cfg_enable_npiv`, `cfg_fcf_failover_policy`, `cfg_scan_down`, `cfg_enable_bbcr`, `nvmet_support`, and many per-node/per-port bitflags (`NLP_*`, `FC_*`, `FCF_*`, `WORKER_*`). The static `lpfcAlpaArray[]` provides AL_PA scan ordering for loop topology discovery.

- **Dependencies and integration role:** This file sits between low-level firmware/mailbox/IOCB plumbing (`lpfc_sli*`, `lpfc_hw*`) and upper transports (`scsi_transport_fc`, FC remote ports, NVMe transport). It calls into ELS/CT/discovery helpers (`lpfc_issue_els_*`, `lpfc_ns_cmd`, `lpfc_disc_state_machine`), transport-facing helpers (`fc_remote_port_add/delete`, `fc_host_post_event`, NVMe registration helpers), and firmware control paths (`lpfc_sli_issue_mbox`, `lpfc_unreg_login`, `lpfc_reg_fcfi`, `lpfc_init_vfi/vpi`). For SLI4 FCoE it also parses firmware FCF records and maintains driver-side priority / round-robin failover structures.

- **FCF / FCoE-specific logic:** A substantial SLI4-only subsystem chooses and maintains the active FCF. `lpfc_match_fcf_conn_list()`, `lpfc_mbx_cmpl_fcf_scan_read_fcf_rec()`, `lpfc_register_fcf()`, `lpfc_mbx_cmpl_fcf_rr_read_fcf_rec()`, `lpfc_unregister_fcf_rescan()` implement initial discovery, connect-table filtering, best-fit / random tie-breaking, and round-robin failover after FLOGI failure or devloss. Config-region-23 parsing (`lpfc_parse_fcoe_conf()`) feeds VLAN/FCF connection policy into that logic.

- **Concurrency / lifetime model:** The code mixes worker thread context, timer callbacks, interrupt-triggered deferred work, and mailbox completions. Correctness depends on strict flag/refcount discipline: `ndlp->lock`, `phba->hbalock`, `vport->fc_nodes_list_lock`, and `work_port_lock` protect different slices of state; `lpfc_nlp_get()/put()` protect nodes across queued work and transport callbacks; devloss paths explicitly detach stale `rport` ↔ `ndlp` associations.

- **Main risks / tricky areas:**  
  Races around devloss, stale `rport` callbacks, and node refcount drops are explicitly handled but remain high-risk.  
  State transitions can trigger nested side effects (transport unregistration, RPI cleanup, rediscovery), so misuse of `lpfc_nlp_set_state()` is dangerous.  
  FCF failover code is policy-dense and highly flag-driven; regressions here could strand discovery or churn registered FCFs.  
  SLI3 and SLI4 behavior diverge often; changes must preserve both paths.  
  Many cleanup paths depend on mailbox completion ordering and on whether unload / PCI error / link loss is in progress.

- **Study notes:**  
  Start by following three threads:  
  `lpfc_mbx_cmpl_read_topology()` -> link up/down handling,  
  `lpfc_disc_start()` -> node discovery progression,  
  `lpfc_nlp_set_state()` -> node backend registration side effects.  
  Then study devloss (`lpfc_dev_loss_tmo_callbk()` / `lpfc_dev_loss_tmo_handler()`) and the SLI4 FCF scan/failover path, since those are the densest control-flow regions. The file is more orchestration/state-management than protocol implementation; understanding flag semantics is more important than line-by-line mailbox mechanics.
