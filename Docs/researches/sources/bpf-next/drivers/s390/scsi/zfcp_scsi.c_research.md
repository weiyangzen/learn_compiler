# Research: sources/bpf-next/drivers/s390/scsi/zfcp_scsi.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_scsi.c`
- Purpose: SCSI midlayer and FC transport integration for zfcp, including I/O dispatch, device lifecycle, error handling, host registration, rport management, protection setup, and FC host statistics.
- Important configuration: module params `queue_depth`, `dif`, `dix`, and `allow_lun_scan`; `zfcp_scsi_host_template` defines queue/eh hooks, scatter-gather limits, sysfs groups, and initiator mode.
- Core symbols/functions: `zfcp_scsi_queuecommand()` gates command submission on rport readiness and zfcp status, then calls `zfcp_fsf_fcp_cmnd()`. `zfcp_scsi_sdev_init()/destroy()` bind SCSI devices to zfcp ports/units and kick ERP reopen. EH paths implement abort, LUN reset, target reset, host reset, and sysfs host reset.
- Dependencies: heavy coupling to `zfcp_ext.h`, `zfcp_fc.h`, `zfcp_dbf.h`, `zfcp_reqlist.h`, SCSI FC transport helpers, ERP routines, QDIO sizing, and FSF command helpers.
- Integration role: main bridge between zfcp adapter/port/unit state and generic SCSI/FC infrastructure. Also manages FC host metadata/statistics and remote-port registration via workqueue-driven add/remove.
- Risks: multiple concurrency domains overlap (`abort_lock`, port list locks, reqlist lock, worker scheduling); `host_scribble` is used as request ID storage and must stay coherent with abort logic; rport work relies on `get_device()/put_device()` discipline; task-management success triggers in-memory nulling of outstanding request `data`, so higher layers must tolerate late completions.
- Study notes: protection support is feature-gated twice, by module params and adapter capability bits; stats reset stores a baseline snapshot and later computes deltas if hardware reset timing permits.
