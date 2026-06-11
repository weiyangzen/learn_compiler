# Research: sources/bpf-next/drivers/scsi/fnic/fdls_disc.c

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fdls_disc.c`
Large state-machine implementation for FNIC FDLS fabric discovery, target discovery, FDMI registration, OXID lifecycle, FC frame construction, timeout handling, and inbound frame dispatch.

- Purpose: drives the FCoE/Fibre Channel login and discovery workflow after link-up, including FLOGI, fabric PLOGI, namespace registration/query, GPN_FT target enumeration, per-target PLOGI/PRLI/ADISC, LOGO handling, and FDMI side flows.
- Important symbols/configuration: many `FDLS_*` states/flags are consumed from `fnic_fdls.h`; retry constants include `FDLS_FDMI_MAX_RETRY`, `FNIC_TPORT_MAX_NEXUS_RESTART`, `SCHEDULE_OXID_FREE_RETRY_TIME`; frame builders like `fdls_init_plogi_frame()`, `fdls_init_logo_frame()`, `fdls_init_fabric_abts_frame()`.
- OXID management: `fdls_alloc_oxid()`, `fdls_free_oxid()`, delayed reclaim via `fdls_schedule_oxid_free()`, reclaim work, and retry work for allocation failures. This is a key concurrency/resource subsystem.
- Timer/state machinery: separate fabric, per-target, and FDMI timers; callbacks retry original operations, escalate to ABTS, or schedule delayed OXID reclaim after abort timeout.
- Receive path: `fnic_fdls_validate_and_get_frame_type()` classifies frames by FC header bits and encoded OXID type; `fnic_fdls_recv_frame()` dispatches to precise handlers.
- Dependencies: `fnic.h`, `fdls_fc.h`, `fnic_fdls.h`, Linux timers/workqueues/lists/spinlocks, FC transport headers, firmware registration helpers like `fnic_fdls_register_portid()`, device helpers like `vnic_dev_add_addr()`.
- Integration role: central control plane for FNIC link establishment and remote-port lifecycle; it bridges raw FC/FCoE frames with SCSI transport registration and cleanup events.
- Risks: extremely stateful and lock-sensitive. Several paths drop frames on state/OXID mismatch by design, so debugging requires correlating `active_oxid_*`, timer flags, and current fabric/tport state. There are also many “send then always arm timer” paths even if transmit fails, which is intentional but easy to misread.
- Study notes: start with the happy path `fnic_fdls_disc_start()` -> `fnic_fdls_start_flogi()/start_plogi()` -> `fdls_process_*_rsp()` chain, then layer in timeout/ABTS recovery. The validation/demux function is the best entry point for understanding inbound control flow.
