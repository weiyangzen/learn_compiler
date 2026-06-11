# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.h

Source group: `group-002433-56f563b3ce8a`
Grouped report: `Docs/researches/groups/group-002433-56f563b3ce8a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.h`
- Purpose: FCoE compile-time declarations and tiny per-port state for the cxgb4 driver.
- Important symbols:
  - `CXGB_FCOE_TXPKT_CSUM_START` / `CXGB_FCOE_TXPKT_CSUM_END`: constants for transmit checksum boundaries.
  - `CXGB_FCOE_ENABLED`: per-port feature flag bit.
  - `struct cxgb_fcoe { u8 flags; }`: minimal FCoE state container embedded in port state.
  - Prototypes for enable/disable and SOF/EOF validation helpers.
- Dependencies/configuration:
  - Entire API is guarded by `CONFIG_CHELSIO_T4_FCOE`.
- Integration role:
  - Header-level switchboard for the optional FCoE support used by port code elsewhere in the driver.
- Risks:
  - Very small state surface means feature enablement is mostly implicit in netdevice flags; callers need to keep `flags` and netdev feature state consistent.
- Study notes:
  - This header is mainly useful as a map of what the FCoE `.c` file is expected to provide.
