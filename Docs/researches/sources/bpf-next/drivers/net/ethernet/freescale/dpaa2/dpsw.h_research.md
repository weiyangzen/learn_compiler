# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.h`
- Purpose: exported DPSW API and data model for DPAA2 switch control.
- Important symbols: switch options, enums for component/flooding/broadcast modes, IRQ indices/events, `struct dpsw_attr`, control-if queue/pool structs, link/TCI/STP/FDB/VLAN/ACL/reflection types, and all function prototypes implemented in `dpsw.c`.
- Dependencies: forward declaration of `struct fsl_mc_io`; kernel integer and bit macro usage in constants like `BIT(0)`.
- Integration role: type-safe front door for switch management, with `dpsw-cmd.h` hidden as transport detail.
- Risks: several enums intentionally alias values, e.g. `DPSW_STP_STATE_DISABLED` and `DPSW_STP_STATE_BLOCKING` are both `0`, so consumers must rely on semantic context. Many structs expose raw arrays of `DPSW_MAX_IF`, which pushes validation burden to callers.
- Study notes: read this first for semantics, then `dpsw-cmd.h` for encoding, then `dpsw.c` for command flow.
