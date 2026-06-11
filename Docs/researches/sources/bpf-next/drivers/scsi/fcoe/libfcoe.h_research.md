# Research: sources/bpf-next/drivers/scsi/fcoe/libfcoe.h

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/libfcoe.h`
- Purpose: local debug/logging header for libfcoe-side code.
- Important symbols/configuration: exported `libfcoe_debug_logging`; bitmasks `LIBFCOE_LOGGING`, `LIBFCOE_FIP_LOGGING`, `LIBFCOE_TRANSPORT_LOGGING`, `LIBFCOE_SYSFS_LOGGING`; logging macros `LIBFCOE_DBG`, `LIBFCOE_FIP_DBG`, `LIBFCOE_TRANSPORT_DBG`, `LIBFCOE_SYSFS_DBG`.
- Dependencies/integration: included by controller, transport, and sysfs sources to keep their logging categories aligned under one module parameter.
- Risks/study notes: macros reference live objects (`fip->lp->host->host_no`, `cdev->id`), so they assume those objects remain valid at log time. Debug output is intentionally cheap when disabled via the outer bitmask guard.
