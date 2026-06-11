# Research: sources/bpf-next/drivers/scsi/scsi_priv.h

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_priv.h`
- Purpose: private internal header for the SCSI midlayer, centralizing internal enums, helpers, and cross-file declarations.
- Important symbols: internal status enum `scsi_ml_status`, helper `scsi_ml_byte()`, `SCSI_SENSE_VALID()`, `SCSI_CMD_RETRIES_NO_LIMIT`, and a wide set of subsystem prototypes for hosts, scanning, error handling, sysfs, procfs, sysctl, netlink, PM, and device handlers.
- Configuration behavior: many declarations are wrapped in `CONFIG_*` gates and replaced with inline stubs or constants, allowing callers to compile without repeated `#ifdef`s.
- Integration role: this is the shared contract among the `.c` files in this subset; it exposes the subsystem seams, especially scan/proc/sysfs/PM entry points.
- Risks/study notes: because this is private API, symbol semantics are tightly coupled to midlayer internals. The stubs hide feature absence cleanly, but they also make it easy to miss when functionality is compiled out.
