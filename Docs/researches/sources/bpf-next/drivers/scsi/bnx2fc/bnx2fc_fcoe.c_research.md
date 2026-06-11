# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_fcoe.c

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_fcoe.c`
- Purpose: top-level driver/module integration: transport registration, CNIC ULP lifecycle, FIP/FCoE RX/TX handling, lport/vport creation, sysfs/controller enablement, host statistics, netevent handling, and module init/exit.
- Important symbols/dependencies: global lists (`adapter_list`, `if_list`), module params (`debug_logging`, `devloss_tmo`, `max_luns`, `queue_depth`, `log_fka`), transport templates (`bnx2fc_transport`, `bnx2fc_transport_function`, `bnx2fc_libfc_fcn_templ`, `bnx2fc_cnic_cb`), per-CPU IO threads plus one shared L2 RX thread, and interface/HBA constructors/destructors.
- Integration role: this file connects libfc/libfcoe to CNIC-backed offload hardware and the SCSI midlayer. `bnx2fc_xmit()` decides whether a frame stays on the software FCoE path or is redirected into an offloaded session; `_bnx2fc_create()` and CNIC start/stop manage controller lifetime.
- Risks/study notes: heavy concurrency and lifecycle coupling across RTNL, `bnx2fc_dev_lock`, per-HBA mutex/spinlocks, kthreads, workqueues, and wait queues. Visible sharp edges include blocking waits in link-down/destroy paths and `bnx2fc_tm_timeout_store()` returning `strlen(buf)` instead of `count`, which is unusual for sysfs writes.
