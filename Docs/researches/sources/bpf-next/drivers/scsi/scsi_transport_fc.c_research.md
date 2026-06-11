# Research: sources/bpf-next/drivers/scsi/scsi_transport_fc.c

Source group: `group-003275-b158d3c45136`
Grouped report: `Docs/researches/groups/group-003275-b158d3c45136_research.md`

## `sources/bpf-next/drivers/scsi/scsi_transport_fc.c`

- **Purpose:** Linux FC transport glue for the SCSI midlayer. It registers FC-specific transport classes, exposes host/rport/vport/starget state through sysfs, manages remote-port and virtual-port lifecycles, posts FC netlink events, handles FPIN statistics, and wires BSG passthrough requests to LLDD callbacks.

- **Important symbols/configuration:**
  - `fc_dev_loss_tmo` module param sets the default remote-port loss timeout.
  - `struct fc_internal` is the central private transport object: embedded `scsi_transport_template`, LLDD callback table `fc_function_template`, and dynamically built sysfs attribute arrays/containers for host, target, rport, and vport objects.
  - Transport classes: `fc_transport_class`, `fc_host_class`, `fc_rport_class`, `fc_vport_class`.
  - Exported integration APIs include `fc_attach_transport`, `fc_release_transport`, `fc_remove_host`, `fc_remote_port_add/delete/rolechg`, `fc_vport_create/terminate`, `fc_host_post_fc_event`, `fc_host_fpin_rcv`, `fc_eh_timed_out`, `fc_block_rport`, `fc_block_scsi_eh`, and `fc_eh_should_retry_cmd`.
  - Large macro families generate sysfs show/store handlers and enum/bitfield name tables. Visible ABI is the sysfs surface itself: attributes like `dev_loss_tmo`, `fast_io_fail_tmo`, `tgtid_bind_type`, `vport_create`, `issue_lip`, and grouped `statistics` / `encryption`.

- **Dependencies:** Relies on SCSI core/transport APIs, FC transport definitions in `<scsi/scsi_transport_fc.h>`, netlink (`scsi_nl_sock`, `struct fc_nl_event`), BSG (`bsg_setup_queue`, `struct fc_bsg_request/reply`), FC ELS/FPIN descriptors from `<uapi/scsi/fc/fc_els.h>`, block layer timeout hooks, and LLDD-provided callbacks in `fc_function_template`.

- **Integration role:**
  - `fc_attach_transport()` binds LLDD capabilities into a `scsi_transport_template`, selectively enabling sysfs attributes based on callback presence.
  - Host setup allocates a per-host workqueue, initializes FC host defaults, and adds a host BSG queue.
  - Remote-port lifecycle preserves SCSI target IDs across transient topology loss using `rports` plus `rport_bindings`, with `dev_loss_tmo` and `fast_io_fail_tmo` driving delayed teardown.
  - Vports are created/deleted through transport-managed sysfs shortcuts and LLDD `vport_create/delete` hooks.
  - FPIN receive path parses TLVs, updates per-host/per-rport counters, then posts an FC netlink event.

- **Risks / noteworthy behavior:**
  - `fc_user_scan()` has a visible nested-loop bug: `tgtlo` is not reset for each channel, so wildcard scans across multiple channels only fully scan the first channel.
  - `fc_host_store_str_function()` and `fc_vport_store_str_function()` copy bytes but do not explicitly NUL-terminate or clear trailing old data; rewriting a shorter string can leave stale suffixes visible via `%s`.
  - Several state mutations happen without obvious locking, notably `fc_rport_set_marginal_state()`, while many other rport transitions are guarded by `host_lock`; this makes the state machine harder to reason about.
  - Extensibility is brittle: attribute counts are fixed by `FC_*_NUM_ATTRS`, and setup paths rely on `BUG_ON(count > ...)`.
  - BSG request validation is local and strict, but actual semantics depend heavily on LLDD callbacks; unsupported callbacks silently remove parts of the ABI surface.

- **Study notes:**
  - The file is best read as four subsystems: sysfs attribute generation, host/rport/vport lifecycle/state machine, event/FPIN handling, and BSG dispatch.
  - The consistent-binding logic around `FC_TGTID_BIND_*` is the key policy layer: it explains why deleted rports may persist in `NOTPRESENT` state rather than being freed.
  - Timeout handling (`fc_remote_port_delete`, `fc_timeout_deleted_rport`, `fc_timeout_fail_rport_io`) is central to how FC transport avoids premature SCSI EH failures during transient link loss.
  - FPIN stats are split by delivery, congestion, and link-integrity descriptors and are maintained separately on hosts and eligible target rports.
