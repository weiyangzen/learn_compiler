# Research: sources/bpf-next/drivers/scsi/scsi_proc.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_proc.c`
- Purpose: implements legacy `/proc/scsi` support for host-specific debug/info files and the classic `/proc/scsi/scsi` add/remove interface.
- Important symbols: `scsi_proc_entry` tracks a proc directory per `scsi_host_template`; `scsi_proc_hostdir_add/rm()` manage per-template directories; `scsi_proc_host_add/rm()` manage per-host files; `proc_scsi_write()` parses `"scsi add-single-device"` and `"scsi remove-single-device"`.
- Dependencies: procfs (`proc_mkdir`, `proc_create_data`, `remove_proc_entry`), seq_file iteration, SCSI lookup/remove/scan helpers, and `scsi_bus_type` iteration for listing attached devices.
- Integration role: low-level drivers expose `show_info` / `write_info` through their host template; userspace can also trigger manual scans/removals through procfs instead of sysfs.
- Risks/study notes: the user command parser is deliberately simple and legacy; it assumes fixed string prefixes and decimal parsing via `simple_strtoul()`. The exposed add/remove mechanism is noted in comments as mostly relevant to older parallel-SCSI style addressing.
