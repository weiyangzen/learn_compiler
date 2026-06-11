# Research: sources/bpf-next/drivers/scsi/libfc/fc_libfc.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_libfc.c`
- Purpose: core libfc module glue: module init/exit, FC-4 provider registration tables, shared helpers for buffer copy and frame header construction.
- Important symbols/config:
  - Module parameter `fc_debug_logging` controls macro-based logging categories.
  - Global provider tables: `fc_active_prov[]` and `fc_passive_prov[]`.
  - Global lport registry guarded by `fc_prov_mutex`, with notifier head `fc_lport_notifier_head`.
  - Init sequence: `fc_setup_fcp()` -> `fc_setup_exch_mgr()` -> `fc_setup_rport()`.
- Dependencies/integration:
  - Depends on provider implementations declared elsewhere (`fc_rport_t0_prov`, `fc_rport_fcp_init`, `fc_lport_els_prov`).
  - `fc_copy_buffer_to_sglist()` is consumed by FCP RX and BSG reply assembly.
  - `fc_fill_hdr()` / `fc_fill_reply_hdr()` are generic FC header builders used throughout request/response handling.
- Integration role:
  - Central registration point for FC-4 upper-layer behavior and lport add/remove notifications.
  - `fc_fc4_conf_lport_params()` advertises target capability flags in `lport->service_params` when an FCP passive provider exists.
- Risks:
  - `fc_copy_buffer_to_sglist()` does direct page mapping/copy loops, so partial-copy behavior and offset/nents maintenance matter to every SG consumer.
  - Provider registration is RCU/mutex mixed; deregistration correctness depends on `synchronize_rcu()`.
- Study notes:
  - Useful mental model: this file is the common infrastructure layer underneath `fc_lport.c`, `fc_rport.c`, and `fc_fcp.c`, not a state machine itself.
