# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_debugfs.c

Source group: `group-003244-90103b9f3f4c`
Grouped report: `Docs/researches/groups/group-003244-90103b9f3f4c_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_debugfs.c`
- Purpose: optional debugfs exposure for per-driver and per-adapter internal state, primarily a raw IOC structure dump and a simple host recovery flag.
- Important symbols: global `mpt3sas_debugfs_root`; `mpt3sas_init_debugfs()` / `mpt3sas_exit_debugfs()` manage the top-level directory; `mpt3sas_setup_debugfs()` creates `scsi_hostN/ioc_dump` and `host_recovery`; `mpt3sas_destroy_debugfs()` removes the per-adapter subtree.
- File operations: `_debugfs_iocdump_open()` allocates a `mpt3sas_debugfs_buffer`, points it directly at the live `struct MPT3SAS_ADAPTER`, and sets length to `sizeof(struct MPT3SAS_ADAPTER)`; `_debugfs_iocdump_read()` exposes that memory through `simple_read_from_buffer`; `_debugfs_iocdump_release()` frees only the wrapper.
- Dependencies: uses `debugfs`, SCSI host numbering, PCI device logging, and a `struct mpt3sas_debugfs_buffer` definition from `mpt3sas_base.h`.
- Integration role: separate from the ioctl/sysfs management plane; meant for developer/operator inspection rather than stable userspace ABI.
- Risks: `ioc_dump` exports the raw in-memory adapter struct layout, so it is highly unstable, architecture-dependent, and potentially sensitive; because the read buffer points at live memory rather than a snapshot, consumers may observe transient/inconsistent state while the adapter changes.
- Study notes: this is intentionally minimal. The main design choice is that debugfs is exposing internal binary memory, not a parsed textual report, so any tooling must track exact kernel struct layout for the build it targets.
