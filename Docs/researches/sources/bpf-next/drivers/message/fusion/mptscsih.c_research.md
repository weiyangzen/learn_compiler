# Research: sources/bpf-next/drivers/message/fusion/mptscsih.c

Source group: `group-002283-8855a68c4720`
Grouped report: `Docs/researches/groups/group-002283-8855a68c4720_research.md`

## `sources/bpf-next/drivers/message/fusion/mptscsih.c`
- Purpose: generic Fusion MPT SCSI host layer. It builds MPI SCSI request frames, manages scatter-gather chaining, completes I/O, performs task management and resets, exposes host sysfs attributes, and provides shared services that SAS/FC/SPI personality drivers call into.
- Important symbols/configuration: queueing path `mptscsih_qcmd`, SG builder `mptscsih_AddSGE`, completion path `mptscsih_io_done`, chain-buffer lifecycle `mptscsih_getFreeChainBuffer`/`mptscsih_freeChainBuffers`; error-handling path `mptscsih_abort`, `mptscsih_dev_reset`, `mptscsih_bus_reset`, `mptscsih_host_reset`, `mptscsih_IssueTaskMgmt`, `mptscsih_taskmgmt_complete`; internal-command path `mptscsih_do_cmd`, `mptscsih_scandv_complete`; RAID helpers `mptscsih_is_phys_disk`, `mptscsih_raid_id_to_num`; exported sysfs group `mptscsih_host_attr_groups`.
- Dependencies: MPT base messaging/frame allocation, Linux SCSI midlayer, DMA/scatterlist APIs, optional power management, and SAS-specific log interpretation (`lsi/mpi_log_sas.h`) for nexus-loss/device-removal-delay behavior.
- Integration role: this is the reusable transport-agnostic SCSI engine beneath `mptsas.c`. The SAS driver uses its queuecommand, timeout/reset handlers, task-management completion, reset handling, RAID classification helpers, and host attributes instead of reimplementing common SCSI plumbing.
- Risks: request bookkeeping depends on `ScsiLookup[]`, `host_scribble`, and chain-index arrays staying consistent across resets and error paths; many branches interpret firmware status codes into Linux `sc->result`, so subtle semantic mistakes can affect retry vs fail behavior; internal command and task-management paths can escalate to IOC reset on timeout; hidden RAID-component handling adds special cases throughout queueing and teardown.
- Study notes: the critical path is `mptscsih_qcmd` -> firmware -> `mptscsih_io_done`. For recovery, study `mptscsih_IssueTaskMgmt` and `mptscsih_taskmgmt_reply`. For SAS integration, focus on how `mptscsih_io_done` and `mptscsih_is_phys_disk` treat deleted targets, nexus loss, and hidden RAID disks.
