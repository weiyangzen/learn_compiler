# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_xport.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_xport.c`
Purpose: top-level xport/device orchestration for EFCT. It binds hardware bring-up/teardown, IO pool creation, FC transport registration, SCSI host/vport creation, periodic stats collection, debugfs, and online/offline/shutdown controls.

Important symbols/configuration:
- `efct_xport_attach()` performs `efct_hw_setup()`, parses frame filters, creates the software IO pool.
- `efct_xport_initialize()` initializes pending-IO bookkeeping, calls `efct_hw_init()`, target init (`efct_scsi_tgt_new_device()`), initiator host init (`efct_scsi_new_device()`), starts periodic stats timer, and creates debugfs.
- Status/statistics:
  - `efct_xport_status()` exposes configured link state, operational port status, speed, stats snapshot, and stats reset.
  - Timer callbacks periodically refresh `xport->fc_xport_stats` via async mailbox commands.
- SCSI/FC transport setup:
  - `efct_scsi_new_device()`, `efct_scsi_del_device()`
  - `efct_scsi_reg_fc_transport()`, `efct_scsi_release_fc_transport()`
  - vport helpers `efct_scsi_new_vport()`, `efct_scsi_del_vport()`, `efct_vport_create/delete/disable()`
  - FC attribute getters `efct_get_host_*`, `efct_get_stats()`, `efct_reset_stats()`, `efct_issue_lip()`
- Operational control: `efct_xport_control()` handles port online/offline, orderly shutdown, and requested WWNN/WWPN overrides.
- Debugfs: `efct_xport_init_debugfs()`, `efct_xport_delete_debugfs()`.

Dependencies:
- Calls nearly every other layer in subset A: hardware init/teardown, IO pool, target init, SCSI host registration, FC transport, domain callbacks.
- Uses Linux FC transport and SCSI midlayer APIs extensively.

Integration role:
- This file is the subsystem entrypoint tying the adapter into the kernel storage stack and into higher-level EFCT control/state transitions.

Risks:
- `efct_xport_initialize()` has multi-stage init; failures after partial success depend on later labels for cleanup and may still leave timer/debugfs/host state gaps.
- `efct_scsi_new_device()` sets `shost->sg_tablesize` from `sli_get_max_sgl()` rather than the reduced preregistered usable count seen elsewhere.
- Stats timer reinitializes `timer_setup()` every cycle; functional, but unusual.
- Online/offline/shutdown correctness depends on domain-free callback ordering and firmware reset state.

Study notes:
- Read as the lifecycle wrapper around `efct_hw.c`.
- The FC transport function tables show what sysfs/transport attributes the driver actively supports versus what it leaves static/null.
