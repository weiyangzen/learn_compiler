# Research: sources/bpf-next/drivers/scsi/fcoe/fcoe.h

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/fcoe.h`
- Purpose: local header for the software FCoE driver, defining driver constants, logging helpers, and the `struct fcoe_interface` wrapper that pairs netdevice-facing state with an embedded `struct fcoe_ctlr`.
- Important symbols/configuration: queue depth constants, WWN/command/XID limits, version/name/vendor strings, debug bitmasks `FCOE_LOGGING` and `FCOE_NETDEV_LOGGING`, and pointer-arithmetic helpers `fcoe_to_ctlr()` / `fcoe_from_ctlr()`.
- Dependencies/integration: relies on `struct fcoe_ctlr` and `struct fcoe_port` layout from libfcoe/libfc-visible structures; `fcoe_netdev()` is the main inline bridge from an `fc_lport` back to the owning `net_device`.
- Risks/study notes: `fcoe_to_ctlr()` / `fcoe_from_ctlr()` assume `struct fcoe_ctlr` and `struct fcoe_interface` are allocated contiguously in a very specific order, so any allocation/layout change would break core object recovery. Logging macros are side-effect-capable wrappers and should be read as conditional execution, not pure formatting helpers.
