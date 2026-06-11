# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-bcm-iproc.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-bcm-iproc.c`
Purpose: Broadcom iProc MDIO mux controller that exposes multiple child MDIO buses through a hardware selector and a parent `mii_bus`.

Important symbols/config: `start_miim_ops()`, switch callback `mdio_mux_iproc_switch_fn()`, bus numbering split between internal/external ranges (`EXT_BUS_START_ADDR`), and optional core clock rate-adjust programming.

Dependencies/integration: Builds atop generic `mdio_mux_init()` and registers a masked parent bus directly with `mdiobus_register()`. Supports clause 22 and clause 45 on the parent side.

Risks: Hardware base alignment workaround rewrites the resource start/end for backward-compatible DTs. Child numbering semantics are controller-specific and encoded in the switch callback, so DT `reg` values are not simple bus indices.
