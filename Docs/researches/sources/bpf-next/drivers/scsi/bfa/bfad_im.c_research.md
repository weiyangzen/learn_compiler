# Research: sources/bpf-next/drivers/scsi/bfa/bfad_im.c

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_im.c`
Purpose: implements the initiator-mode SCSI shim: SCSI host template callbacks, I/T nexus lifecycle bridging, command submission/completion, workqueue-backed transport object updates, and IM module bootstrap/teardown.

Important symbols/configuration: SCSI entry points live in `bfad_im_scsi_host_template` / `bfad_im_vport_template`. Completion callbacks from lower layers include `bfa_cb_ioim_done()`, `bfa_cb_ioim_good_comp()`, `bfa_cb_ioim_abort()`, and `bfa_cb_tskim_done()`. ITNIM lifecycle is bridged through `bfa_fcb_itnim_alloc/free/online/offline()` and processed asynchronously in `bfad_im_itnim_work_handler()`. Host allocation and module setup go through `bfad_im_scsi_host_alloc()`, `bfad_im_module_init()`, and `bfad_im_probe()`.

Dependencies: built on `bfad_drv.h`, `bfad_im.h`, kernel SCSI/FC transport APIs, IDR management, workqueues, and many BFA HAL/FCS helpers (`bfa_ioim_*`, `bfa_tskim_*`, `bfa_fcs_itnim_*`, `fc_remote_port_*`, etc.).

Integration role: this file is the data path and most of the midlayer integration. It creates SCSI hosts, maps FC remote ports to SCSI targets, queues commands into hardware, handles error recovery (abort/LUN reset/target reset), manages queue-depth adaptation, and posts vendor AENs via FC transport.

Risks: error-handling paths are subtle. `bfad_im_abort_handler()` actively polls until `host_scribble` changes, then calls `scsi_done(cmnd)` itself, which is delicate because completion ownership is otherwise callback-driven. `bfad_im_queuecommand_lck()` assumes `cmnd->device->hostdata` points to valid ITNIM data and uses `host_scribble` as the in-flight HAL handle. ITNIM state transitions cross interrupt context and workqueue context; list membership and `fc_rport` lifetime depend on careful sequencing. LUN masking changes both hardware policy and SCSI device scan flags.

Study notes: follow three paths separately: command I/O flow, task-management/error recovery flow, and ITNIM/rport discovery flow. `bfad_im_supported_speeds()` and `bfad_fc_host_init()` are the host-capability population helpers that pair with `bfad_attr.c`.
