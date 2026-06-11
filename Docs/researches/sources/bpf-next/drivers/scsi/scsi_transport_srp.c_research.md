# Research: sources/bpf-next/drivers/scsi/scsi_transport_srp.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/scsi_transport_srp.c`
Purpose: implements the SCSI RDMA Protocol transport class glue for SRP hosts and remote ports, including sysfs attributes, rport lifecycle, reconnect/recovery timers, and transport template registration.

Important symbols/configuration:
- `struct srp_internal` wraps `scsi_transport_template`, transport function table `srp_function_template`, and attribute containers for host/rport sysfs.
- `srp_tmo_valid()` enforces timeout combinations for `reconnect_delay`, `fast_io_fail_tmo`, and `dev_loss_tmo`; exported for LLD/users.
- `srp_parse_tmo()` accepts integer seconds or `"off"` and maps off to `-1`; exported.
- Sysfs attrs: `port_id`, `roles`, `delete`, `state`, `reconnect_delay`, `failed_reconnects`, `fast_io_fail_tmo`, `dev_loss_tmo`.
- Rport state machine is guarded by `srp_rport_set_state()` and `rport->mutex`; legal transitions are intentionally restricted.

Dependencies:
- SCSI core transport/device APIs (`scsi_block_targets`, `scsi_target_unblock`, `shost_for_each_device`, transport containers/classes).
- Workqueue infrastructure via `system_long_wq` and delayed work items for reconnect / fail-fast / device-loss handling.
- LLD callbacks from `srp_function_template`: `reconnect`, `rport_delete`, `terminate_rport_io`, default timeout pointers, feature flags.

Integration role:
- `srp_attach_transport()` builds a transport template tailored to LLD capabilities, conditionally exposing sysfs controls.
- `srp_rport_add()` / `srp_rport_del()` publish/unpublish SRP remote ports as child devices of a `Scsi_Host`.
- `srp_reconnect_rport()` is the main recovery entrypoint: blocks queueing, invokes LLD reconnect, resets timers/state on success, or escalates failure state/timers on error.
- `srp_timed_out()` hooks SCSI timeout handling so blocked SRP devices can keep waiting when fast-fail/dev-loss are disabled.

Risks:
- Timer/state interactions are subtle: `store_reconnect_delay()`, `srp_reconnect_work()`, `__srp_start_tl_fail_timers()`, and `srp_stop_rport_timers()` all manipulate overlapping delayed work and require state/mutex discipline.
- `store_srp_rport_delete()` and `rport_dev_loss_timedout()` call into LLD deletion logic; teardown ordering with host removal is sensitive.
- `shost_to_rport()` assumes at most one SRP rport child and warns otherwise.

Study notes:
- Read `srp_reconnect_rport()` together with `__rport_fail_io_fast()` and `__srp_start_tl_fail_timers()`; that is the recovery policy core.
- Host-private `shost_data` is used only for `next_port_id`, initialized by `srp_host_setup()`.
