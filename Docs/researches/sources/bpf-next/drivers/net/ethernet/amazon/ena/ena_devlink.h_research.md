# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.h

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.h`
- Purpose: devlink-facing declarations for ENA.
- Important symbols: `ENA_DEVLINK_PRIV(devlink)` accessor macro and the alloc/register/free helper prototypes.
- Dependencies: `ena_netdev.h` and `<net/devlink.h>`.
- Integration role: lets the rest of the driver treat devlink as a thin wrapper around `struct ena_adapter *`.
- Risks: the private area stores a pointer-to-pointer style payload; callers must only use it with devlinks allocated by `ena_devlink_alloc()`.
- Study notes: small header; nearly all behavior is in `ena_devlink.c`.
